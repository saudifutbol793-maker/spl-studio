# ALL ABOUT SPL STUDIO

Offline graphic studio for **ALL ABOUT SPL — HOME OF SAUDI FOOTBALL (@SAUDIFUTBOL)**, installed on iPhone as a Home Screen app.

**App URL:** https://saudifutbol793-maker.github.io/spl-studio/

Install: open the URL once in Safari → Share › Add to Home Screen. See [SETUP.md](SETUP.md).

## Privacy
All photos and logos are processed on the iPhone. The app blocks every network connection
(Content-Security-Policy `connect-src 'none'`); this repository contains only the app code and icons.

## Releasing an update (same URL)
1. Replace `index.html` with the new version.
2. In `sw.js`, change `VERSION` (e.g. `aaspl-studio-v0.4` → `aaspl-studio-v0.5.1`) so iPhones fetch the new files.
3. Commit to `main`. GitHub Pages republishes automatically within 1–2 minutes.
4. On the iPhone, close and reopen SPL Studio (twice if needed). Check More › Device check for the new version number.

| File | Purpose |
|---|---|
| `index.html` | The complete app (single file) |
| `sw.js` | Offline cache |
| `manifest.webmanifest` | Home Screen app name, icon, full-screen mode |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | App icons |
| `OFL-Oswald-font-license.txt` | Licence for the embedded headline font |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |
