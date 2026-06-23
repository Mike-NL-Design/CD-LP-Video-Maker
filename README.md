# CD & LP Video Maker v8.4

Test it here:  https://mike-nl-design.github.io/CD-LP-Video-Maker/

A single-file, browser-based tool that turns an MP3 (or several MP3s back-to-back) into an MP4 video with an animated cover-art visualizer — spinning CD/vinyl record, LED spectrum analyzer, analog VU meters, or horizontal LED VU meters — plus optional background, circular logo, and artist/title overlay.

Everything runs client-side in the browser. No server, no upload, no install — just open the HTML file.

## Features

- **Visual styles:** Cover + spinning CD, Cover + spinning vinyl LP, LED spectrum analyzer (white or colored), analog VU meters (classic or retro warm), horizontal LED VU meters
- **Multi-track export:** select multiple MP3s and they're rendered back-to-back into one seamless MP4 (gapless, sample-accurate track transitions)
- **Customizable look:** background image/video, circular logo, cover art, artist & title overlay, spin speed, reflection/vignette/shadow toggles
- **Live preview:** see your settings animate in real time before exporting
- **Native MP4 export:** records the canvas + audio directly to an `.mp4` file using the browser's built-in `MediaRecorder` API

## Getting Started

### Option 1 — Just open it
Download `CD-Video-Maker-8_4.html` and open it in a recent version of **Chrome, Edge, or another Chromium-based browser**. (Firefox/Safari have incomplete `MediaRecorder`/`captureStream` support and aren't recommended.)

### Option 2 — Host it with GitHub Pages
1. Push this repo to GitHub.
2. In your repo settings, enable **GitHub Pages** (Settings → Pages → Deploy from branch → `main` → `/root`).
3. Rename `CD-Video-Maker-8_4.html` to `index.html` (or set it as the Pages entry file) so it loads at your Pages URL automatically.

### Option 3 — Electron desktop build
If you want a standalone Windows/Mac/Linux app instead of a browser tab, this HTML file can be wrapped with Electron. (Not included in this repo — ask if you want an Electron build added.)

## Usage

1. **Cover Image** (required) — your album/single artwork.
2. **Audio** (required) — select one MP3, or multiple to render them back-to-back into a single video.
3. *(optional)* Background, Circular Logo, Artist/Title text.
4. Pick a **Disc Type / visualizer style** under Style Options.
5. Hit **Export MP4** and wait — export runs in real time (a 4-minute song takes ~4 minutes to render).

## Browser Requirements

- A Chromium-based browser (Chrome, Edge, Brave, Opera, or Electron) with support for:
  - `HTMLCanvasElement.captureStream()`
  - `MediaRecorder`
  - `Web Audio API` (`AudioContext`, `decodeAudioData`)

## License

See [LICENSE](LICENSE).

## Credits

Mike-NL-Design/nlBiertjenl - https://github.com/Mike-NL-Design

Built with ❤️ — if this saved you time, consider [buying me a coffee](https://buymeacoffee.com/nlbiertjenl).

When someone makes a fork/changes or whatever let me know, like to see it :)
