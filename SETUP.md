# ALL ABOUT SPL STUDIO v0.4 — iPhone Home Screen setup (free, one time)

After this setup you open **SPL Studio** from its own Home Screen icon: full screen,
no Safari or Chrome in daily use, and it works offline.

## What you need
- A free GitHub account (github.com). No payment, no Apple developer account, no app signing.
- Safari on the iPhone — **once**, only to add the icon.

## Steps
1. Sign in at github.com → **New repository** → name it `spl-studio` → **Public** → Create.
2. **Add file › Upload files** → upload ALL files from this folder:
   `index.html`, `manifest.webmanifest`, `sw.js`, `apple-touch-icon.png`, `icon-192.png`,
   `icon-512.png`, `OFL-Oswald-font-license.txt` → **Commit changes**.
3. Repository **Settings › Pages** → Source: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → **Save**.
   Wait 1–2 minutes until the page shows “Your site is live at …”.
4. On the iPhone, open `https://YOUR-GITHUB-NAME.github.io/spl-studio/` in **Safari**.
5. Tap **Share › Add to Home Screen › Add**.
6. Open **SPL Studio** from the Home Screen. Done — Safari is no longer needed.

## Daily use
Create tab → choose photo + both logos → headline → **Generate Design** → adjust in **Edit** →
**Export PNG** → **Save to Photos** (then tap **Save Image** in the iOS share sheet) or **Share to an app…**
Projects: More › Save project → **Save to Files**. Your current design is also autosaved on the iPhone.

## Updating to a new version
Upload the new `index.html` (and `sw.js`) to the same repository, replacing the old ones.
Close and reopen the app twice; it picks up the new version.

## Privacy
The app's code is public on GitHub (required for free Pages hosting), but your photos and logos
never leave the iPhone: the page blocks every network connection and processes images on the device.

## Licences
Headline typeface: Oswald, © The Oswald Project Authors, SIL Open Font License 1.1 (see OFL-Oswald-font-license.txt).
