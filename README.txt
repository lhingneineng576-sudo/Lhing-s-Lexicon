LHING'S LEXICON PWA

FILES INCLUDED
- index.html: app interface
- styles.css: appearance
- app.js: vocabulary, flashcards, quiz, backups, install prompt
- manifest.webmanifest: installation metadata
- sw.js: offline cache
- icon-192.png and icon-512.png: app icons

HOW TO PUBLISH
Upload every file in this folder together to any static HTTPS web host. Do not open index.html only from your phone's Files app: service workers and installation require a web server/HTTPS.

AFTER PUBLISHING
1. Open the hosted address on your phone.
2. Android/Chrome: browser menu > Install app or Add to Home screen.
3. iPhone/Safari: Share > Add to Home Screen.
4. Open once online so the offline cache is created.

DATA
Words are stored locally in the browser on that device. Use Progress > Export backup regularly. Import the JSON backup to restore or move words to another phone.
