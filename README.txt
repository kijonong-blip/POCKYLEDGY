POCKET LEDGER — INSTALLABLE WEB APP

FILES
- index.html: the app
- manifest.webmanifest: install metadata
- sw.js: offline cache
- icons/: app icons

IMPORTANT
A Progressive Web App must be opened from an HTTPS website (or localhost) to install and use offline caching. Opening index.html directly from Downloads will still let the basic app run in many browsers, but installation and service-worker offline support will not work.

EASIEST DEPLOYMENT
1. Upload the contents of this folder to a static hosting service such as GitHub Pages or Netlify. Keep the folder structure intact.
2. Open the resulting HTTPS website in Chrome on Android.
3. Use the Install app button if it appears, or Chrome menu > Install app / Add to Home screen.
4. Use the same browser profile and device to retain local records.

DATA
Transactions are saved in localStorage on this device/browser. They do not automatically sync to another device. Export CSV regularly as a backup. The initial ₱400 starting balance and six expenses totaling ₱305 are preloaded for Dec 21, 2026.
