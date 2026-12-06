NUMCHECK APK (Capacitor)
1. New GitHub repo, upload the CONTENTS of this apk/ folder (keep .github/workflows/build.yml and assets/).
2. Actions > Build APK > Run workflow. After 4-6 min download the artifact NumCheck-APK (zip with app-debug.apk).
3. Install, open Settings tab, set API URL + API key, Save & Test.

Features: Scan, Bulk (dedupe, copy/share CSV), History, Usage (plan badge, remaining limit),
owner key manager (only visible with the owner key), English/Hindi, QR scan, icon + splash.
QR scan needs camera permission and a device whose WebView supports BarcodeDetector. If not supported the app says so.
Debug APK only. A signed release build for Play Store is a separate step.
