# Audio Spectrum Studio

A local, browser-based audio visualizer and music video renderer, developed by Mete Yarıcı in collaboration with ChatGPT.

[ Türkçe README ](README.tr.md)

## How it started

While producing *The Light of Umay*, a Turkic shamanic music video, we wanted a glowing, music-reactive spectrum for DaVinci Resolve. The Reactor installer failed in Resolve 21.2.0.6 because Lua functions such as `package` and `dofile` were unavailable. Instead of relying on a plugin, we built our own local tool with ChatGPT. Through iterative feedback it grew from a transparent spectrum overlay into a small music video studio, adding backgrounds, effects, render controls and short test exports.

## Features (v0.6.1)

- FFT-based audio analysis and live Canvas preview; MP3/WAV input.
- Neon bars, mirror spectrum, dots and blocks; adjustable colors, glow and dimensions.
- Image or looping video backgrounds with 16:9 cover cropping.
- Stars, rings, embers, fog, smoke, aurora and simulated 3D particles/vortex.
- Transparent ProRes 4444 MOV (silent overlay) or H.264/AAC MP4 with music.
- 720p, 1080p, 4K; 24/25/30/60 FPS; six-second preview export with selectable start time.
- Start/Stop, progress, approximate FPS and ETA; optional macOS VideoToolbox encoding.

## Installation

Requirements: Node.js 22 recommended, FFmpeg on PATH, a modern browser (Chrome recommended). No npm dependencies.

On macOS with Homebrew:

```sh
brew install node ffmpeg
```

On Ubuntu/Debian, install FFmpeg with `sudo apt install ffmpeg` and install Node.js 22 using your preferred Node distribution. On Windows install Node.js and FFmpeg and add both to PATH.

Download or clone this repository, open a terminal in its root and run:

```sh
node --version
ffmpeg -version
node server.mjs
```

Open <http://127.0.0.1:8765>. Stop the server with Ctrl+C.

## Usage

1. Select an audio file and play it to preview the spectrum.
2. Adjust Spectrum and Effects. For MP4, select a background in Arka Plan and choose MP4 in Export.
3. Enable optional Background FX, Atmosphere FX or 3D Effects.
4. Set resolution, FPS, preset and preview start time in Export.
5. Click Preview 6s to test, Start for the full video or Stop to cancel. Preview is limited by the remaining audio duration.
6. Download the result. In Resolve, place a transparent MOV above the background video and the original music on an audio track.

## Architecture

`index.html` — UI and Canvas preview; `core.mjs` — FFT and colors; `fx.mjs` / `atmosphere.mjs` — procedural effects; `render.mjs` — CPU RGBA frame generation and direct MP4 or ProRes encoding; `server.mjs` — local HTTP API, FFmpeg jobs and MP4 composition.

## Limitations and roadmap

Experimental local-only project, not a hardened public web service. The UI is currently Turkish/mixed English. Effects are CPU-based, not Three.js/WebGL; 4K and long renders may be slow. MP4 streams frames directly to FFmpeg without an intermediate MOV; progress and ETA are approximate. VideoToolbox is macOS-only and hardware support varies. MOV playback in browsers is not guaranteed; download and inspect in an editor. Intermediate render files are cleaned after jobs; completed outputs and uploaded audio remain until cache clearing. Clear Render Cache deletes retained outputs, so download them first. Disk space is checked using an approximate estimate. Cross-platform and alpha-channel end-to-end validation remain outstanding. Planned: GPU shaders, tests and localization.

## Contributing

Issues and pull requests are welcome. Include OS, Node/FFmpeg versions, settings and reproducible steps. Do not upload private or copyrighted media without permission.

## Credits and licensing

Project direction and iterative testing: Mete Yarıcı. Code and documentation developed with OpenAI ChatGPT. A software license should be selected by the maintainer before public release; no license is implied by this draft.

## Screenshots

Screenshots show the previous v6 UI with a demo background; the v6.1 disk/cache controls are not shown.

![spectrum](docs/screenshots/spectrum.png)

![atmosphere](docs/screenshots/atmosphere.png)

![export](docs/screenshots/export.png)
