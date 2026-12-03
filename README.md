# Dancefloor

[![license: MIT](https://img.shields.io/badge/license-MIT-orange.svg)](LICENSE) ![single file](https://img.shields.io/badge/single%20file-no%20dependencies-brightgreen) ![no tracking](https://img.shields.io/badge/telemetry-none-lightgrey)

Dancing characters that react to your music. Cats, ghosts, robots or blobs bounce, squash and throw particles on every beat, from your microphone, an audio file, or a built-in demo beat.

A browser take on music-reactive desktop pets like BongoCat and DyberPet. Nothing to install, original art drawn in code, runs on any device.

![Three cats on the demo beat, Ember theme](docs/cats.png)

Ghosts, robots (the chest meter follows the music) and blobs:

![Ghosts](docs/ghosts.png)
![Robots](docs/robots.png)
![Blobs](docs/blobs.png)

## Start here

1. Download `dancefloor-1.0.1-offline.zip` from the [latest release](https://github.com/lumiocraft/dancefloor/releases/latest) and unzip it.

2. Open `index.html` in a browser. No build step, no server.

3. Press a key or click to start; the [Controls](#controls) section lists what each one does.

## Try it

Live: https://lumiocraft.github.io/dancefloor/

## Run it locally

1. Download `index.html` (or clone the repo).
2. Open it in Chrome, Edge, Firefox or Safari.
3. Press **Demo beat**, **Audio file**, **Mic** or **Tab audio**.

To dance to YouTube or Spotify Web: press **Tab audio**, pick the tab, and tick **Share tab audio**.

No build step, no server, no network requests.

## Controls

| Control | Options |
|---|---|
| Source | Mic, audio file (any format your browser plays), shared tab audio (Chrome/Edge), demo beat at 118 bpm |
| Clip | 10 second WebM recording of the canvas plus sound, saved to your downloads |
| Characters | Cats, ghosts, robots, blobs |
| Dancers | 1, 3, 5 or 7 |
| Theme | Ember, Sunset, Mint, Mono |

![Sunset theme](docs/sunset.svg)

## How it reacts

The Web Audio analyser measures bass, treble and overall level. A sudden bass rise above a threshold counts as a beat and triggers squash and particles. Overall level sets how far the dancers bob, bass opens the mouth, and treble widens the arm swing. The spectrum bars run along the bottom.

## Honest limits

- The microphone needs permission, and browsers only allow it on `https://` pages or `file://`/localhost. Opening the file directly works.
- Tab audio uses the browser's screen-share picker, so it works in Chrome and Edge, not Firefox or Safari. Whole-system audio is only offered on Windows and ChromeOS. The tab-audio and clip buttons were not exercised in the headless screenshot run; test them in your browser.
- Beat detection is a simple bass threshold. Quiet or very bass-light tracks may not trigger beats.
- Screenshots above are real renders of the app on the demo beat, taken in headless Chrome.

## Design

Warm charcoal background with solid fills, no gradients and no glow. Each frame is drawn on an opaque background, so there is no motion trail. Ember and Sunset use oranges and reds for energy, Mint uses greens, Mono is neutral. Buttons are plain text so the page has no coloured icons.

## Licence

MIT. See [LICENSE](LICENSE).

---

Made by Lumiocraft - https://github.com/lumiocraft
