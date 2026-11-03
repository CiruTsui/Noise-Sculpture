# Noise Sculpture

A pair of browser-based, no-install audio/video toys. Both are single static HTML files — open them directly or serve the folder with any static file server (e.g. GitHub Pages).

## `index.html` — Noise Sculptor 3D
A microphone-reactive 3D sculpture built with p5.js (WEBGL). Speaking or playing sound near your mic spawns glowing shapes whose size follows volume. Supports mouse-drag and gamepad (Pro-controller-style) camera control.

## `dj-studio.html` — Listening to the Tongue
Load your own black-and-white video and audio clips and play them like a sampler/DJ table, right in the browser:

- **Two decks (A/B)**, 4 pads each (8 total). Drag & drop files onto a deck (auto-fills empty pads) or drop directly onto a single pad. Click a pad, or use the keyboard, to trigger it.
- **Keyboard control:** Deck A = `Q W / A S`, Deck B = `U I / J K`.
- Per-pad **LOOP** / **HOLD** buttons (beveled, tactile) plus **V**(olume) and **P**(itch/speed) faders. Hover a pad and press **L**/**H** to toggle loop/hold, or **1–8** to retune it to Do Re Mi Fa Sol La Ti Do.
- A circular **jog wheel** at the center: whatever pad you trigger loads onto it, spins while playing, and can be scratched by dragging (mouse/trackpad/touch) — seeking playback position with a synthesized scratch-noise texture for a more realistic feel. It layers every currently-playing video together, each one's opacity following its own volume fader.
- **Deck volume faders**, a **crossfader** between decks, and a master **filter knob** (sweeps from lowpass/muffled to highpass/thin).
- **Record Mix** captures the visualizer + mixed audio together and exports a downloadable `.webm` video of whatever you perform.
- A monochrome, line-based interface to match black-and-white source footage.
- 100% client-side — your files are loaded via the browser's File API and never leave your machine.
