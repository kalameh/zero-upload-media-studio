# Zero-Upload Media Studio

A single-file, offline video studio that runs entirely in your browser. Trim and compress video, extract lossless WAV audio, and capture frames — **your files never leave your device**. There is no server, no backend, and no upload: the whole app is one HTML file.

فارسی: [README.fa.md](README.fa.md)

## Features

- **Trim & Compress** — pick a range on the interactive dual-handle timeline (drag the handles, scrub the track, or type exact times with ±0.1s nudges), then re-encode in real time via Canvas + MediaRecorder:
  - Output resolution: original, 1080p, 720p, or 480p (downscale only, encoder-safe even dimensions)
  - Frame rate: 24 / 30 / 60 fps
  - Bitrate presets: 5 Mbps, 2.5 Mbps, 1 Mbps, 500 kbps
  - Output format: whichever MediaRecorder codecs your browser actually supports (MP4 / WebM variants are detected at runtime — nothing unsupported is offered)
  - Option to strip the audio track; live progress bar with cancel
- **Extract Audio** — decodes the file and renders the exact selected range offline (faster than real time) to an uncompressed **16-bit PCM WAV**, with stereo/mono and 44.1 kHz / 22.05 kHz options.
- **Frame Snapshot** — captures the current frame at full native resolution as PNG, JPEG, or WebP (adjustable quality), with an instant preview.
- **Built-in sample clip** — a 6-second demo video (with synthesized audio) is generated locally on the spot, so you can try every tool without a file at hand.
- **Before/after comparison** — output preview with original vs. output size and the percentage saved.
- **Bilingual UI** — Persian (RTL) and English (LTR) toggle, plus dark/light themes.

Input formats are whatever your browser can play (typically MP4, WebM, MOV; MKV works in some browsers).

## How to use

No build step, no dependencies, nothing to install:

1. Download `index.html`.
2. Open it in a modern browser — double-click it (`file://` works), or serve the folder statically with any web server, e.g. `python3 -m http.server`.
3. Drop a video onto the page (or use the built-in sample), set the trim range, choose a tab, and export. Results are downloaded through your browser like any other file.

## The zero-upload guarantee — and how to verify it

The promise is literal, and you don't have to take anyone's word for it:

- The file contains **no network code at all**: no `fetch`, no `XMLHttpRequest`, no `WebSocket`, no beacons, no external URLs, no CDN fonts, no analytics. Every asset (CSS, icons, the sample video) is generated or embedded inside the one file.
- All media flows through in-memory `blob:` URLs created from your local file; exports are ordinary browser downloads of locally produced blobs.

Verify it yourself in under a minute:

1. Open your browser's developer tools → **Network** tab, then use the app end to end. The only request you will ever see is the page itself (plus possibly a harmless `/favicon.ico` probe). Loading files, processing, and downloading produce **zero** network requests.
2. Search the file's source for `fetch(`, `XMLHttpRequest`, `WebSocket`, or `http` — there are no matches.

## Browser requirements

- A current Chromium-based browser, Firefox, or Safari with:
  - `MediaRecorder` (required for Trim & Compress and the sample generator)
  - Web Audio API (`decodeAudioData` + `OfflineAudioContext`) for WAV extraction
  - Canvas 2D for frame capture and rendering
- Notes:
  - Video export happens in **real time** (a 1-minute clip takes ~1 minute) and the tab must stay active while it runs — the UI reminds you of this.
  - The exact output codec inside the MP4/WebM container is chosen by your browser's MediaRecorder (e.g. Chromium may encode VP9-in-MP4, which some players — notably Safari/QuickTime — cannot open). WebM output is the safer choice for sharing.
  - Files whose metadata reports no finite duration (some live-recorded streams) are rejected with an error message.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Kalameh.
