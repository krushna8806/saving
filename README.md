# CashRoot

A daily savings tracker with a hacker-terminal look. Set a target amount and a number of days, log what you save each day, and see how far along you are.

Example: save ₹50,000 in 150 days, add ₹250 today, and CashRoot shows what you have saved, what remains and the percentage complete.

## Features

- **Accounts:** register and log in with a username and password. Passwords are salted and hashed in the browser with PBKDF2.
- **Personal greeting:** greets you by name in text and in voice: "Hello, (username). Are you ready to achieve your target soon?"
- **Target setup:** choose an amount and a number of days, and edit both at any time. Existing entries are kept and the plan is recalculated.
- **Daily entries:** add the amount saved with a date and an optional note. Quick buttons for ₹50, ₹100, ₹250 and ₹500.
- **Progress dashboard:** progress ring with percentage, saved, remaining and target amounts, current day, days left, and whether you are ahead of or behind plan.
- **Progress chart:** your savings plotted against the plan.
- **Saving tips:** daily amount needed to finish on time, estimated finish date at your current pace, and how many days sooner you finish if you save ₹50, ₹100 or ₹200 more per day. Also shows your streak and habit tips.
- **Full logs:** every saving entry, plus an activity log of logins, entries, deletions and target changes.
- **Voice:** text-to-speech greetings and updates, with a Hindi accent, Hindi or Indian English option and a robot-level slider.
- **Backup and restore:** download your data as a JSON file and restore it on any device.
- **Installable:** works as a Progressive Web App with its own icon, full-screen mode and offline support.

## Tech

Plain HTML, CSS and JavaScript in a single `index.html`. No frameworks, no build step, no server.

- `localStorage` for data
- Web Crypto API (PBKDF2) for password hashing
- Web Speech API for voice
- Service worker and web manifest for install and offline use

## Run it

Open `index.html` in a browser, or host the folder with GitHub Pages.

To host on GitHub Pages: go to **Settings → Pages**, choose branch `main` and folder `/ (root)`, then save. Your app will be live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Install on your phone

1. Open the live address in Chrome on Android.
2. Tap the three-dot menu, then **Install app** (or **Add to Home screen**).

To make an `.apk`, paste the live address into [PWABuilder](https://www.pwabuilder.com), choose **Package for stores**, then **Android**.

## Voice notes

Voices come from the device, not from the app. For a Hindi accent, install a Hindi voice in Android Settings, Text-to-speech output. If none is installed, the app uses the closest available voice.

## Data and privacy

All accounts and savings are stored only in the browser on your device. Nothing is sent to a server. This also means:

- Clearing browser data deletes your savings, so download a backup regularly (Settings → Download backup).
- There is no password reset.
- Each address (for example a local file and a GitHub Pages URL) has its own separate storage.

## Project files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | App name, icons and colors for installing |
| `sw.js` | Service worker for offline use |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons |

## License

Add a license of your choice, for example MIT.
