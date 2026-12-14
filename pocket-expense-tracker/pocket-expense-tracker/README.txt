POCKET LEDGER - OFFLINE EXPENSE TRACKER

This is an installable, offline-capable Android web app (PWA). It stores expenses and custom categories in the browser's local storage on the device. It does not upload data.

INSTALL ON ANDROID
1. Put this folder on a static HTTPS host (for example, GitHub Pages or Netlify). Service workers and PWA installation require HTTPS (localhost is also supported for testing).
2. Open the hosted index.html in Chrome on Android.
3. Open Chrome menu (three dots) > Install app or Add to Home screen.
4. Launch Pocket Ledger from the home screen. After the first successful load, the app shell works offline.

FEATURES
- English/Bangla interface
- Quick expense entry with date and amount
- Built-in common categories
- Custom category memory and prefix suggestions (e.g. type D to suggest Dudh)
- Dashboard totals, today's spending, monthly count and average
- Date-wise history and edit/delete
- Monthly category and daily reports
- CSV export
- Local-only storage, no account or network backend

IMPORTANT
- Browser data is stored locally. Clearing Chrome site data or uninstalling/resetting the browser may erase it. Export CSV periodically for a backup.
- This folder is not a signed native APK. It is an Android-installable PWA. To create a Play Store/native APK, package it with a Trusted Web Activity or a native Android wrapper and sign it.
