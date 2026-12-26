# SCA Bill Scanner

Mobile web app for pump staff to scan Indian Oil credit bills and PSM bills and save them to the pump's Google Sheets.

- Live page: https://aptarak.github.io/sca-bill-scanner/
- Repository: https://github.com/aptarak/sca-bill-scanner
- This repository holds only the scanner screen (HTML, manifest, icons). It contains no passwords, PINs, spreadsheet IDs or API keys.
- The page talks to the existing Google Apps Script backend. Staff still sign in with their name and the scanner PIN, and the backend checks the PIN before reading or saving anything.

## Use on a phone

1. Open the live page in Chrome (Android) or Safari (iPhone).
2. Optional: use the browser menu and choose **Add to Home Screen**.
3. Enter your name and scanner PIN, then tap **Camera** to scan.

## Owner note

The Apps Script backend must include the `doPost` JSON API and be deployed as a new version. Until then the page shows "Backend update needed".
