# Anime Ball Battle - Android installable PWA

## Included
- `index.html`: your game, preserved with PWA metadata and service-worker registration.
- `manifest.webmanifest`: install name, icon, and standalone display settings.
- `sw.js`: caches the game for offline reopening after its first successful load.
- `icons/`: 192px and 512px app icons.

## Install on Android
1. Upload the **contents** of this folder to a static HTTPS host. GitHub Pages is one option.
2. Open the published website in Google Chrome on Android.
3. Open Chrome's menu and choose **Install app** or **Add to Home screen**.
4. Confirm. The Anime Ball Battle icon will appear on your home screen.

## Updating the installed game
When you change the game, replace `index.html` on the host and publish the new files. Keep the same website address. The service worker uses a versioned cache; when publishing a future update, change `anime-ball-battle-v1` in `sw.js` to `anime-ball-battle-v2` (and increment again for later updates). Reopen the app online so it can receive the new version.

## Important
- A PWA needs an HTTPS website (or localhost) to be installable. Opening the HTML file directly from phone storage is not enough.
- Offline support starts after the app has loaded successfully online at least once.
- The game already uses localStorage for some save features; those saves are kept by the browser on that device.
