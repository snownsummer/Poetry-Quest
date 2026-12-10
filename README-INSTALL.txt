# Poetry Quest — installable app

This folder is a Progressive Web App (PWA) version of Poetry Quest. It keeps the existing app in `index.html` and adds an app manifest, install icons, and an offline service worker.

## Publish it (one-time setup)
A PWA must be opened from an HTTPS website (or localhost) for installation and offline support. A file opened directly from Files or a local HTML viewer cannot install as a PWA.

An easy free option is GitHub Pages:
1. Sign in to GitHub and create a new **public** repository, for example `poetry-quest`.
2. Upload **all the contents of this folder** to the repository's root (index.html, manifest.webmanifest, service-worker.js, and the `icons` folder). Do not upload only the ZIP.
3. In the repository, open **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the site. The address will look like `https://YOUR-USERNAME.github.io/poetry-quest/`.
5. Open that address on your device.

## Install
- **iPad/iPhone:** Open the published link in Safari → Share → Add to Home Screen → Add. (The app needs to be opened in Safari for this.)
- **Android:** Open the published link in Chrome → menu (⋮) → Install app or Add to Home screen.
- **Computer:** In a supported browser, use the install icon in the address bar or browser menu.

## Notes
- The first visit needs internet so the app shell can be cached. After that, the app shell can open offline.
- Your poems, settings, and progress are stored in that browser/device's local storage. They do not automatically sync between devices. Avoid clearing the browser's website data if you want to keep them.
- Browser speech voices depend on the device and may have limited offline availability.
- If you publish an update later, the service worker cache version can be changed in `service-worker.js` (the `CACHE_NAME`).
