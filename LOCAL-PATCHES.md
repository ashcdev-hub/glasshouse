# Local patches (not for upstream)

This clone is deployed to one rooted LG OLED55C26LD (webOS 10.3.1-3006).
The changes below are local customizations on top of upstream; redeploys
from this clone keep them, upstream updates overwriting these files lose
them. Backups of each deployed file live beside it on the TV
(`home.html.bak-*` in `assets/`).

## `lib/home.js` — developer app icons (commit `c0168171`)

`iconPath()` falls back to `apps.getIconPath()` when launch points report a
bare filename or none, so developer-installed apps (whose launch-point icon
is not an absolute path) show their icon on Home tiles instead of a
letter tile.

## `assets/home.html` — Home screen presentation

- Weather credit suppressed: `wxCredit` text is always cleared (the
  element hides itself while empty), so no “Weather data by …” line shows
  beside the weather. Open-Meteo data is CC BY 4.0; upstream credits it
  wherever shown.
- Centred preview modal: while a preview (not in-tile, not fullscreen) is
  on, `#preview` is fixed at the screen centre (640×360 picture, dim
  backdrop that takes no clicks). The name/signal columns beside it are
  hidden by local choice.
- Centred clock/date and weather lines: `#clock`, `#date` and `#wxLine`
  are centred in their blocks (#when is a fixed 520px box sized for the
  digits, so centring the clock text keeps date and time on one centre
  at any hour width).
