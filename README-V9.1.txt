RideLog V9.1.0 — Stability Repair

WHAT CHANGED
- Added safe local-data parsing: if the main localStorage record is malformed, RideLog tries the last safe snapshot before starting a new empty profile. It does not clear browser storage.
- Normalizes incomplete vehicle records before rendering.
- Exposes the app renderer to the cloud module and adds visible startup/runtime error reporting.
- Firebase sign-in, account creation, Google sign-in and Sync Now now show readable errors instead of failing silently.
- Bumped the service-worker cache and added versioned script URLs to avoid stale JavaScript.
- Preserved the manual-only cloud sync design and the existing Firebase project configuration.

UPLOAD
1. Keep a fresh JSON backup of your current app data. Do not clear browser data.
2. Extract this ZIP. Upload/replace these four files in the GitHub repository root: index.html, app.js, firebase-sync.js, sw.js.
3. Keep manifest.json and icon.svg as they are.
4. Wait for GitHub Pages to finish deploying, then close the old RideLog tab and open the app link again.
5. If it still fails, send the exact message shown in the Cloud Sync status area.

IMPORTANT
- This repair has passed JavaScript syntax checks and a startup smoke test with a simulated DOM. It has not been live-tested against your Firebase account or your actual browser data.
- Cloud sync still requires Firebase Authentication Email/Password to be enabled and the UID-protected Firestore rules to be published.
- Do not delete local site data or uninstall the PWA as a troubleshooting step.
