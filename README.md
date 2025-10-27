# Friendship Letter Generator

A tiny, single-page web app that creates a shareable friendship letter page (optionally including a YouTube video) encoded in the URL. The generated link can be copied, previewed, or shared on WhatsApp. The receiver opens the link and sees a personalized letter, embedded video, animated starfield background, and a WhatsApp reply button.

Features
- Sender form: your name, friend name, WhatsApp number, YouTube link, autoplay option
- Generates a shareable URL with all fields encoded in query params
- Preview of the personalized page when the link is opened
- Embedded YouTube video with autoplay handling (muted autoplay where needed)
- Animated starfield background and sparkle cursor trail
- Responsive layout and "frosted glass" UI
- Copy link, Open preview, Share on WhatsApp actions

How to run locally
1. Download the files (index.html, styles.css, script.js).
2. Open index.html directly in a browser for basic testing, or serve with a static server to avoid any quirks:
   - Python 3: `python -m http.server 8000` then open `http://localhost:8000/`
   - Node: `npx http-server`
3. Fill in the form and click "Generate Link". Copy or share the generated URL.

Notes about autoplay and mobile
- Many mobile browsers block autoplay with sound. The app sets `mute=1` when autoplay is requested to increase the chance video will autoplay. Autoplay behavior depends on the user's browser.
- WhatsApp share uses `https://api.whatsapp.com/send?...` so it works on both phones and web.

Files included
- index.html — app markup and basic structure
- styles.css — all visuals (starfield canvas is absolute; UI cards are frosted glass style)
- script.js — app logic: form handling, URL param parsing, video embed, starfield, sparkle cursor, sharing and copy functions

License
Use as you like. Attribution not required but appreciated.
