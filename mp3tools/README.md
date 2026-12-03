# MP3 Trimmer

A single-page web app that trims the start/end of audio files in the browser and saves MP3s.
No server, no uploads, no build step. Works offline once opened (installable as a PWA).

## Step to install the page on phone
- Open it on your phone in Chrome → menu → **Install app / Add to Home screen**.

All paths are relative, so it works in a subfolder like the one above.
When you change any file, bump `CACHE` in `sw.js` (e.g. `mp3-trimmer-v2`) so installed copies update.

## Credits
MP3 encoding: LAME via lamejs (LGPL) – see LAME-LICENSE.txt. `lame.js` is kept as a separate file on purpose.
