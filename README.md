# RG Accounting — PWA / Offline build

This folder is prepared for the GitHub repository **rg-apps**.

## Deploy to GitHub Pages
1. Upload **all files in this folder** to the root of the `rg-apps` repository (not inside another folder).
2. In GitHub, open **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Open the published HTTPS site once while online. The service worker installs and caches the app shell.
5. On Android Chrome, use **⋮ → Install app** or **Add to Home screen**.

## Offline behavior
- After the first successful online load and service-worker installation, the app shell opens offline.
- Company/accounting data continues to be stored locally in this browser on this device (existing app behavior).
- Use the app's Backup feature regularly; browser storage is not a substitute for an external backup.
- The service worker caches the app shell and same-origin static assets. It does not sync local data between devices.

## Included
- `index.html` — RG Accounting application
- `manifest.webmanifest` — installable PWA metadata
- `sw.js` — offline app-shell cache
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon.png` — original RG logo app icons

The app requires HTTPS for service-worker/PWA installation. GitHub Pages provides HTTPS.
