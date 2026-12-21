# Jellyfin Plex Theme

A CSS-only, Plex-inspired theme for **Jellyfin Web**: dark graphite surfaces, Plex-gold accents, cleaner poster cards, no Favorites section, and libraries in the left drawer instead of the Home page top row.

## Install (recommended — jsDelivr)

> Use jsDelivr, **not** `raw.githubusercontent.com`. GitHub serves raw files as
> `text/plain` with `X-Content-Type-Options: nosniff`, so browsers reject the
> `@import` as a stylesheet. jsDelivr serves `text/css`.

1. Open **Jellyfin Web** in a browser (this does not affect native/mobile/TV apps).
2. Put this line in the Custom CSS field:

```css
@import url("https://cdn.jsdelivr.net/gh/scroftster/jellyfin-plex-theme@main/theme.css");
```

3. **Save**, then hard refresh (`Cmd+Shift+R` in Brave/Chrome, `Ctrl+F5` in Windows).

### Where the Custom CSS field is

- **Jellyfin 10.11 and newer:** `Settings → Display → Custom CSS` (per user, applies to that browser/device). Jellyfin removed admin-dashboard CSS injection in 10.11 for security reasons.
- **Older versions (≤10.10):** `Dashboard → General → Custom CSS` (server-wide). Some builds also expose it under `Dashboard → Branding`.

If you do not see the field, you are likely on 10.11+ and must use your own **user Settings → Display** page, not the admin Dashboard.

## Install (manual paste)

Copy the full contents of [`theme.css`](./theme.css) into the Custom CSS field, save, and hard refresh.

## Verify it is actually loading

Before debugging selectors, confirm CSS injection works at all. Temporarily replace the field with:

```css
body { background: #ff0000 !important; }
```

Save and hard refresh.

- **Page turns red:** CSS is loading — the theme issue is selector/version mismatch (see below).
- **No change:** you are either in a client that does not support custom CSS, the wrong field, or the save did not apply. Custom CSS is only supported in Jellyfin Web; native apps, Jellyfin Vue, and the 10.11+ admin dashboard do not apply it.

Also check the browser console (DevTools → Console) for a message like *"Refused to apply style ... MIME type ('text/plain')"* — that means a raw GitHub URL is still being used.

## What it changes

- Plex-like dark palette (`#1f1f1f` / `#141414`) with gold accent (`#e5a00d`)
- Gold progress bars, selection states, and primary buttons
- Cleaner top bar / drawer styling
- Poster cards with hover lift + stronger play overlay
- More cinematic item detail backdrop treatment
- Styled dialogs, inputs, menus, and playback OSD
- Favorites hidden; libraries moved to the left drawer (Home "My Media" row hidden)

## Notes

- CSS-only: no plugin install required.
- Supports both **Jellyfin 12's Modern (React/MUI)** UI and the **Desktop (Legacy)** UI, plus 10.9–10.11 legacy class names. It themes the main client (home, libraries, detail, player).
- Jellyfin 12 **does not apply Custom CSS to the admin dashboard** (`/dashboard`) at all — that is a Jellyfin security decision, not a theme bug. After saving, navigate to the **Home** page to see the theme. Admin pages will stay default-styled.
- Hard refresh is required after every CSS change (browser caches the stylesheet).

## Files

- `theme.css` — the theme
