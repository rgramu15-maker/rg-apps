RG Sales Report 1.0 — PWA package

GitHub Pages deployment:
1. Upload the contents of this folder into the target app folder in your GitHub repository.
2. Keep index.html, manifest.json and service-worker.js together.
3. Keep the icons folder and its two PNG files.
4. Enable GitHub Pages for the repository/folder as appropriate.
5. Open the HTTPS GitHub Pages URL in Chrome on Android.
6. Use Chrome menu > Install app (or Add to Home screen).

Offline availability:
Open the app online once and allow the service worker to finish installing. The app shell is then cached for offline launch.
Existing app logic and UI source are retained; this package adds PWA metadata, icons and offline app-shell caching.
