RG ACCOUNTING - GITHUB PAGES PWA

Upload ALL files and folders in this package to the ROOT of your GitHub repository:
- index.html
- sw.js
- manifest.webmanifest
- icons/ (both PNG icons)

Then enable GitHub Pages from Settings > Pages > Deploy from a branch > main > /(root).
Open the published HTTPS website while online and wait a little for the first cache to finish.
Then reload once. After that, test by turning off internet and reopening the app.

IMPORTANT:
1. Do not delete old browser data or uninstall the old downloaded HTML app before exporting/backing up its data.
2. Browser data from a downloaded content:// HTML file does NOT automatically move to the GitHub Pages website. Export a full JSON backup from the old app and import it in the new website app.
3. Offline support requires one successful online visit first. A brand-new device cannot load the app for the first time without internet.
4. IndexedDB is stored per browser/device. Offline changes on two devices do not automatically sync with each other. Cloud sync needs a separate backend.
5. The service worker caches the app shell (HTML, manifest, icons). It does not cache external websites or provide cloud sync.
