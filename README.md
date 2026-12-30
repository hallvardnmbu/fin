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
`--spacing` and `--offset` for geometry. The `--modal-edge` and
`--modal-hover` colors are shared by all popup surfaces and options.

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
  Menu icons must remain transparent, showing the row’s background only
  when that row is hovered or focused.
- Modern: open an MUI confirmation and library popover; ensure normal
  (non-popup) lists are unaffected.

## Motion and item details

The TV layout reduces decorative motion and uses a dim, unblurred full-screen modal backdrop. Backdrop and dialog animations retain a nonzero duration so Jellyfin's animation-completion handlers still run. Desktop/mobile card overlays and artwork fades use `--motion` (90ms); TV uses 1ms. This does not change the player's seek bar, OSD controls, chapter cards or Next Episode dismissal transition. Jellyfin's native scroller may still request smooth scrolling in JavaScript.

Browsing cards use consistent static focus outlines, preserve Jellyfin's card sizes and Fin's seen-card opacity, and align plain captions without changing logo and visual-card footers. The detail page highlights the compact Play/Resume action with a fill change, keeps secondary actions visible and wraps them if needed. Tags are plain inline text rather than directional focus targets. Full-width track selectors on TV give directional focus a closer target and follow the synopsis; browsers supporting visual reading order also place them after the synopsis. Older keyboard layouts retain their original order so Tab navigation remains logical.

On a real TV, verify rapid directional focus across seen/unseen library cards, opening/closing a dialog, selecting a version or audio/subtitle track, and starting playback. Compare responsiveness on the actual device; desktop viewport tests do not establish GPU performance.
