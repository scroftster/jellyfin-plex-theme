# Jellyfin Plex Theme

A custom CSS theme that gives Jellyfin a Plex-inspired look: dark graphite surfaces, Plex gold accents, cleaner poster cards, and a more cinematic detail/player style.

## Install (recommended)

In Jellyfin:

1. Go to **Dashboard → General**.
2. Scroll to **Custom CSS**.
3. Paste:

```css
@import url("https://raw.githubusercontent.com/scroftster/jellyfin-plex-theme/main/theme.css");
```

4. Click **Save**.
5. Hard refresh the web app (`Ctrl+F5` / `Cmd+Shift+R`).

## Install (manual)

Copy the contents of [`theme.css`](./theme.css) into **Dashboard → General → Custom CSS** and save.

## What it changes

- Plex-like dark palette (`#1f1f1f` / `#141414`) with gold accent (`#e5a00d`)
- Gold progress bars, selection states, and primary buttons
- Cleaner top bar / drawer styling
- Poster cards with hover lift + stronger play overlay
- More cinematic item detail backdrop treatment
- Styled dialogs, inputs, menus, and playback OSD
- Subtle rounded corners and shadows

## Notes

- This is a **CSS-only** theme (no plugin install required).
- It targets Jellyfin Web 10.9+ (including 10.10/10.11). Some selectors may need small tweaks across Jellyfin versions.
- It themes the web UI. Official mobile/TV apps have limited or no custom-CSS support.
- For best results, use Jellyfin's default dark theme as the base.

## Customize

Edit the variables at the top of `theme.css`:

```css
:root {
  --plex-bg: #1f1f1f;
  --plex-accent: #e5a00d; /* Plex gold */
}
```

## Files

- `theme.css` - the theme
