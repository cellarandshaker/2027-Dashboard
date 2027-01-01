2027 DASHBOARD — PRIVATE FIRST VERSION

Files:
- index.html: the app
- manifest.webmanifest: installable app metadata
- sw.js: offline cache
- icon.svg: app icon

TRY IT:
1. Open index.html in a modern browser to preview the app.
2. Data is stored in that browser on that device.
3. Use Settings (gear) > Export backup regularly.

INSTALL AS AN APP:
A PWA generally needs to be served from HTTPS (or localhost) to install and use its service worker. This ZIP is ready to host on a free static HTTPS host, such as GitHub Pages. Once hosted, open the URL in Chrome on Android and use the browser menu's Install app / Add to Home screen option.

IMPORTANT:
- This is a first prototype, not a production-audited application.
- It has no account, cloud sync, analytics, or external libraries.
- Browser storage can be erased by clearing site data. Keep exported JSON backups somewhere private.
- Entries are stored locally using browser localStorage.
- The starter goal numbers are editable and can be changed inside the app.
