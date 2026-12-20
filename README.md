# CashRoot: install on your phone

This folder is the full CashRoot app. It runs in any browser, installs like an app, and opens offline.

Files: `index.html` (the app), `manifest.webmanifest`, `sw.js` (offline support), 3 icons. Keep them all in the same folder.

## Option 1: Install as an app (fastest, no APK)

1. Create a new GitHub repository, for example `cashroot`, set to Public.
2. Upload every file in this folder to the repository root (Add file, Upload files).
3. In the repository open Settings, Pages. Under Branch choose `main` and `/ (root)`, then Save.
4. After a minute your app is live at `https://YOUR-USERNAME.github.io/cashroot/`.
5. Open that address in Chrome on your Android phone. Tap the three-dot menu, then Install app (or Add to Home screen).
6. CashRoot now has its own icon, opens full screen and works offline.

## Option 2: Get a real .apk file

Do Option 1 first so your app has a public address, then:

1. Open https://www.pwabuilder.com on any computer or phone.
2. Paste your app address and press Start.
3. Press Package for stores, choose Android, and generate the package.
4. Download the zip. It contains the .apk file to install directly and an .aab file for the Play Store. Follow the short instructions inside the zip.
5. Copy the .apk to your phone and open it. Allow installing from this source when Android asks.

## Moving your data

Savings are stored inside the browser or app where you use them, and each address has its own storage. If you already used the preview version:

1. In the old version open Settings, Download backup (or Show backup text).
2. In the new app open the login screen, Restore from backup, and import it.
3. Log in with your same username and password.

Take a backup now and then. There is no server and no password reset.

## Voice

The voice comes from your phone. For the Hindi accent, install a Hindi voice in Android Settings, Text-to-speech output, Google. Then pick the style in the app under Settings, Voice style.
