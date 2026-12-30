# Custom CSS for Jellyfin via Caddy

This setup assumes Caddy has network access to Jellyfin, and that both containers can reach a shared folder of static assets (CSS, fonts, etc.) mounted read-only into Caddy.

Example using Podman with Caddy in front of Jellyfin, both containers on a shared network.

## Podman network

Caddy needs to reach Jellyfin by name, so both containers must share a network:

```bash
podman network create jellynet
```

## Jellyfin container

```ini
[Container]
ContainerName=jellyfin
Image=docker.io/jellyfin/jellyfin:latest

Network=jellynet

...
```

## Caddyfile

```caddyfile
(style_handler) {
    handle /style/* {
        root * /style
        uri strip_prefix /style
        file_server
    }
}

http://{{ ip or hostname }} {
    import style_handler
    reverse_proxy jellyfin:8096
}
```

`jellyfin` here refers to Jellyfin's `ContainerName`; Podman's DNS on a shared network resolves it automatically, so no hardcoded IP is needed.

## Caddy container

```ini
[Container]
ContainerName=caddy
Image=docker.io/library/caddy:latest

Network=jellynet

Volume={{ path to Caddyfile }}:/etc/caddy/Caddyfile:ro,z
Volume={{ path to style assets on host }}:/style:ro,z

PublishPort=8080:80/tcp
PublishPort=8443:443/tcp

...
```

## Jellyfin configuration

Set the Custom CSS field under **Dashboard → General → Branding** (`http://{{ ip }}:8080/web/#/dashboard/branding`; the exact URL fragment may shift between Jellyfin versions) to:

```css
@import url("http://{{ ip }}:8080/style/stylesheet.css");
```

Use an **absolute URL**, not a relative one as some clients fail to resolve relative `url()` paths for CSS injected dynamically into the page, but resolve absolute URLs correctly.

## Popup styling

The `Modals` section in `stylesheet.css` is the single place to maintain
popup surfaces, headers, scrolling content, actions, remote focus and
playback popups. Modals reuse the theme’s `--radius`, `--border`,
`--spacing` and `--offset` for geometry. Panels use `--popup` and
`--modal-edge`. Menu selections keep their background unchanged; the
outline provides the hover, focus and active cue. A selected MUI value
keeps a thinner outline when focus moves away. Menu rows keep `--radius` so the selection corners stay visibly
rounded. Menu panels use `calc(var(--radius) + var(--offset) + var(--border))`
to account for the actual inset; an anchored action-sheet content wrapper
adds only the padding. This keeps the outer and inner corners concentric.

Classic Jellyfin Web (including the 10.11.x TV layout) uses `formDialog`
and `actionSheet` classes; Jellyfin 12.x Modern also uses MUI Dialog,
Menu and Popover classes. Both get the same restrained panel, dividers
and padded actions. Full-screen overlays are blurred when the browser
supports the required CSS; otherwise the original dim backdrop is retained.
Direct form footers remain outside the scrolling body. Footers nested
inside a form stay in that form, sticky on supported mouse/touch clients
and in normal flow on TV so directional navigation can reach them.
No changes to Jellyfin's own focus, event, or dismissal handlers are needed.

Suggested quick check after updating the imported CSS:

- Desktop and phone: edit metadata, open a confirmation, open sort and
  playback options, and scroll a long form. Verify Save/Cancel remain
  readable and reachable, including with the on-screen keyboard open.
- Tizen (classic): open the same menus, move focus with the remote, scroll
  to the last option/Save, and use Back to close. Check that the active
  focus outline is visible and playback menus do not obscure the video.
  Menu icons and rows must remain transparent when hovered or focused;
  check that the first and last outline corners align with the panel.
- Modern: open an MUI confirmation and library popover; ensure normal
  (non-popup) lists are unaffected.
