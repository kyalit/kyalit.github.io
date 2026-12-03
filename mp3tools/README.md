# MP3 Trimmer + Joiner

Two small web tools (index.html = home, trim.html = Trim, join.html = Join) that trim the start/end of songs or join several into one MP3, all in the browser.
No server, no uploads, no build step. Works offline once opened (installable as a PWA).

## Put it on GitHub Pages
1. Create a new GitHub repository (e.g. `mp3-trimmer`) and upload **all files in this folder**
   (index.html, trim.html, join.html, lame.js, sw.js, manifest.webmanifest, the icons folder, LAME-LICENSE.txt).
2. Repo → **Settings → Pages** → Source: **Deploy from a branch**, Branch: `main`, folder `/ (root)` → Save.
3. After a minute your site is at `https://<your-username>.github.io/mp3-trimmer/`.
4. Open it on your phone in Chrome → menu → **Install app / Add to Home screen**.

All paths are relative, so it works in a subfolder like the one above.
When you change any file, bump `CACHE` in `sw.js` (e.g. `mp3-trimmer-v2`) so installed copies update.

## Later: Play Store
Package the hosted site as a Trusted Web Activity with PWABuilder (pwabuilder.com) or Bubblewrap.
You will need a Google Play developer account, a privacy policy page ("files never leave your device")
and the Digital Asset Links file those tools generate.

## Credits
MP3 encoding: LAME via lamejs (LGPL) – see LAME-LICENSE.txt. `lame.js` is kept as a separate file on purpose.
