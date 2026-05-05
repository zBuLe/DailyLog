# Daily Log PWA

A progressive web app for logging daily activities and outputting markdown.

## Files

- `index.html` — the app
- `manifest.webmanifest` — PWA manifest
- `sw.js` — service worker (offline support)
- `icon-192.png`, `icon-512.png` — app icons

## Deploy to GitHub Pages

1. Create a new public repo (e.g. `daily-log`).
2. Drop all the files in this folder into the repo root and commit/push.
3. In the repo: **Settings → Pages → Source: Deploy from branch → main / (root)**.
4. Wait ~1 minute. Your app is live at `https://<your-username>.github.io/daily-log/`.

## Install on phone

**Android (Chrome):** open the URL, tap the menu (⋮), choose **Install app** or **Add to Home screen**. You may also see an install prompt at the bottom of the screen.

**iOS (Safari):** open the URL, tap the **Share** button, then **Add to Home Screen**. (iOS doesn't show an automatic prompt — this is the only way.)

Once installed, it opens like a regular app, runs offline, and your entries are saved automatically to the device.

## Updating after changes

1. Edit your files, push to GitHub.
2. **Bump the cache version** in `sw.js` (change `daily-log-v1` to `daily-log-v2`, etc.). This forces installed PWAs to fetch the new version on next launch.

If you don't bump the cache version, users will keep seeing the cached old version until they manually clear it.

## Data persistence

Entries auto-save to the device's localStorage as you type. They survive closing the app, but are tied to that specific device — they don't sync across devices. To start a new day, hit **Reset**.
