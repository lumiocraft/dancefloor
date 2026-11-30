# Lumio Dancefloor

[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) ![single file](https://img.shields.io/badge/single%20file-no%20dependencies-brightgreen) ![no tracking](https://img.shields.io/badge/telemetry-none-lightgrey)

Dancing characters that react to your music. Cats, ghosts, robots or blobs bounce, squash and throw particles on every beat, from your microphone, an audio file, or a built-in demo beat.

A browser take on music-reactive desktop pets like BongoCat and DyberPet. Nothing to install, original art drawn in code, runs on any device.

![Neon theme, three cats on the demo beat](docs/neon.svg)

## Try it

Live: https://lumiocraft.github.io/lumio-dancefloor/

## Run it locally

1. Download `index.html` (or clone the repo).
2. Open it in Chrome, Edge, Firefox or Safari.
3. Press **Demo beat**, **Audio file** or **Mic**.

No build step, no server, no network requests.

## Controls

| Control | Options |
|---|---|
| Source | Mic, audio file (any format your browser plays), demo beat at 118 bpm |
| Characters | Cats, ghosts, robots, blobs |
| Dancers | 1, 3, 5 or 7 |
| Theme | Neon, Sunset, Mint, Mono |

![Sunset theme](docs/sunset.svg)

## How it reacts

The Web Audio analyser measures bass, treble and overall level. A sudden bass rise above a threshold counts as a beat and triggers squash and particles. Overall level sets how far the dancers bob, bass opens the mouth, and treble widens the arm swing. The spectrum bars run along the bottom.

## Honest limits

- The microphone needs permission, and browsers only allow it on `https://` pages or `file://`/localhost. Opening the file directly works.
- It listens to a microphone or a file, not to your system audio. To react to what your PC is playing, route it through a virtual audio cable and pick that as the mic.
- Beat detection is a simple bass threshold. Quiet or very bass-light tracks may not trigger beats.
- Screenshots above are real renders of the app on the demo beat, taken in headless Chrome.

## Licence

MIT. See [LICENSE](LICENSE).
