# Daily — installable PWA

A minimalist daily streak tracker. These files make it installable on your iPhone
home screen, running fullscreen and offline. Your data stays on your device.

## What's in here
- `index.html` — the app
- `manifest.json` — app name, icon, fullscreen settings
- `sw.js` — service worker (offline support)
- `icons/` — home-screen icons

## Install on your iPhone (no Mac, no Xcode, no fee)

A service worker only runs over HTTP(S), not from a file opened directly. Pick ONE
of the hosting options below, then add to your home screen.

### Option A — Free static hosting (recommended, permanent)
1. Create a free account on GitHub, Netlify, Cloudflare Pages, or Vercel.
2. Upload this whole `daily` folder.
3. Open the URL it gives you in **Safari on your iPhone**.
4. Tap the **Share** button → **Add to Home Screen** → **Add**.
5. Launch it from the new icon. It opens fullscreen and works offline.

GitHub Pages example: create a repo, upload these files, enable Pages in
Settings → Pages → deploy from the main branch root. Your URL will look like
`https://yourname.github.io/daily/`.

### Option B — Serve from your computer on the same Wi-Fi (temporary)
From inside this folder, run a tiny local server, then open your computer's
local IP in Safari on the phone (same Wi-Fi network):

    python3 -m http.server 8080

Then on the phone visit `http://<your-computer-ip>:8080/` and Add to Home Screen.
Note: iOS may limit offline features over plain HTTP from a local IP; Option A
(real HTTPS host) is the reliable one.

## Updating the app later
Edit `index.html`, bump the `CACHE` name in `sw.js` (e.g. `daily-v2`),
re-upload. The new version takes over on next launch.

## When you'd want the $99 Apple Developer route instead
Only if you later want push notifications, App Store distribution, or a build
that never expires as a true native app. For personal use, this PWA is enough.
