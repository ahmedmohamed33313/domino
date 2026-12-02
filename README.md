# Domino

Arabic-first dominoes game that runs in the browser (installable PWA) and as an Android app. Supports two rule sets: Egyptian dominoes and All Fives.

## Screenshots
![Main menu](docs/screenshot-menu.svg)
![Solo game against the bot](docs/screenshot-game.svg)

## Features
- Play solo against a bot with adjustable difficulty
- Online play with friends (peer-to-peer using PeerJS, TURN relay for tough networks)
- Draw and Block modes
- Five table themes (cafe, royal, night, neon, sand)
- Arabic and English interface, in-game tutorial and rules
- Works offline after the first load (service worker)

## Download
Get the Android APK and the Windows build from the [Releases](https://github.com/ahmedmohamed33313/domino/releases) page.

## Tech
Plain HTML, CSS and JavaScript in a single `index.html`, a service worker (`sw.js`) and a web app manifest. No build step. Open `index.html` through any static server to run it locally.

## License
MIT, see [LICENSE](LICENSE).
