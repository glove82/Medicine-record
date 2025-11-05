Cattle Medicine Record - PWA bundle
-----------------------------------
Files:
- index.html        : Single-file React + Babel app (development; for production build use bundler)
- manifest.json     : PWA manifest
- sw.js             : Basic service worker for offline caching
- README.txt        : This file

How to use:
1) Quick test (without HTTPS) - open index.html in a browser on your phone. Some service worker features may require hosting over HTTPS or localhost.
2) To install as a proper PWA and enable offline service worker caching, host the files on a static HTTPS host:
   - GitHub Pages (free), Netlify, Vercel, or any static file host.
3) Once hosted over HTTPS, open the site in mobile Chrome/Edge and choose 'Install app' from the browser menu to add to home screen.
   - On Android Chrome this prompts PWA install.
   - On iOS Safari, use 'Add to Home Screen' (iOS does not support service workers as fully as Android; some functionality may differ).
4) For a native-like installable APK, use tools like PWABuilder or Trusted Web Activity build flows (not included here).

Notes:
- This bundle is intended for local/onsite use. It stores records in localStorage on the device and allows CSV/JSON export for backups or inspections.
- For a production-grade app (app store distributions, multi-device sync, stronger security), a backend and proper build steps are recommended.

If you'd like, I can:
- Produce a production-ready build (compiled JS, minified) and package it into a ZIP for hosting.
- Walk you through hosting on GitHub Pages and installing on Android step-by-step.
