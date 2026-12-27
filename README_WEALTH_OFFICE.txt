# THE WEALTH OFFICE — private local edition

## What this build does
- Stores your financial records only in this browser profile on this device.
- Encrypts the complete data object using AES-GCM-256. The encryption key is derived from your passphrase using PBKDF2-HMAC-SHA-256 (310,000 iterations).
- Exports an encrypted JSON backup; the backup is not readable without your passphrase.
- Includes a PWA manifest and service worker for offline app-shell use after the first successful visit.
- Automatically locks after five minutes of inactivity and when the page is backgrounded.

## Important limitations
- This is a local-first web app, not a native iOS application. Safari web apps do not provide a general-purpose Face ID API for encrypting arbitrary local app data. This build therefore uses a strong master passphrase. A native iOS app would be required for proper Keychain + LocalAuthentication (Face ID) integration.
- The app must be served from an HTTPS origin for WebCrypto and PWA installation. Hosting the static files does not upload your financial records; the server only serves the app code. Do not add analytics or third-party scripts.
- Data is tied to this Safari website origin and browser profile. Clearing website data, using Private Browsing, or changing the domain can remove or isolate it. Export encrypted backups regularly and test a restore before relying on them.
- The app shell is cached for offline use after first load. First installation and initial load require internet access.
- The app is not independently security-audited. Do not treat it as a substitute for a regulated financial platform or secure document vault.

## Deploying privately
Upload all files in this folder to a static HTTPS host. The host receives only the app files, not the encrypted vault content. Keep the domain stable because browser storage is scoped to the origin.

## Install on iPhone
1. Open the HTTPS app URL in Safari.
2. Create a unique master passphrase (12+ characters; a longer passphrase is better).
3. Tap Share → Add to Home Screen.
4. Export an encrypted backup and store it somewhere separate from the iPhone.
