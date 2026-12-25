# Ultimate ERP Android App package (PWA source)

This package contains your Ultimate ERP v8.3 HTML app prepared for GitHub Pages / PWA.

## Files
- `index.html` — your ERP v8.3 app
- `manifest.json` — app name, colors, install metadata
- `service-worker.js` — basic app-shell cache
- `icons/` — 192px and 512px app icons

## Publish using GitHub Pages
1. Create a new GitHub repository named `Ultimate-ERP`.
2. Upload all files and the `icons` folder to the repository root (not inside another nested folder).
3. In repository Settings → Pages, choose Deploy from a branch, branch `main`, folder `/ (root)`.
4. Wait until GitHub Pages publishes the site.
5. Open the published site in Chrome and test login, stock, billing, Excel import, reports and backup.
6. Then use PWABuilder to package the published PWA as an Android app (TWA). Use a unique package ID such as `io.github.sidhikkumbhar478_ctrl.ultimateerp` if the builder accepts it.

## Important
- Take an ERP JSON backup before switching to the APK.
- This app currently stores ERP records in browser localStorage. Keep the same published origin and package configuration for updates.
- The ERP loads Tailwind, SheetJS, JsBarcode and QRCode libraries from CDNs, so those functions need an internet connection unless the libraries are later bundled locally.
- Do not uninstall or overwrite another app that uses a different package ID. Use a unique package ID for Ultimate ERP.
- The signing key must be saved safely. Future APK updates must use the same signing key and package ID.
