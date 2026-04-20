# Call Recorder

A browser-based call recorder that captures system audio and/or microphone audio in real time, with automatic voice activity detection, waveform visualization, and local storage via IndexedDB.

## Features

- **System audio + mic capture** — uses Chrome's `getDisplayMedia` to grab tab/system audio, mixed with microphone input
- **Voice activity detection** — starts recording automatically when audio exceeds the silence threshold; stops after a configurable period of silence
- **Live waveform visualizer** — real-time canvas-drawn waveform showing current audio input
- **Persistent storage** — all recordings saved to IndexedDB and survive page refreshes
- **Playback & management** — play, download, or delete any recording directly in the browser
- **Wake Lock API** — keeps the screen awake so the app runs continuously without user interaction
- **No backend** — 100% client-side, single `index.html` file

## How to Use

1. Open the app in **Chrome** (required for system audio capture)
2. A screen-share permission dialog will appear — select the tab or screen you want to capture audio from, and make sure **"Share audio"** is checked
3. Optionally grant microphone access when prompted (mixed automatically with system audio)
4. The status indicator will switch to **Listening** — the app is now monitoring for audio
5. Speak or play audio — recording starts automatically when the level exceeds the threshold
6. After 3 seconds of silence (configurable), the recording stops and is saved automatically
7. Each recording appears in the list below with playback controls, a download button, and a delete button

## Settings

| Setting | Default | Description |
|---|---|---|
| Silence threshold | 8 | RMS level below which input counts as silence |
| Silence timeout | 3s | How long silence must last before recording stops |

## Deployment

The app is deployed via Netlify. Connect the GitHub repo and Netlify will detect `netlify.toml` automatically — no build step required.

**Publish directory:** `/` (root)

## Browser Compatibility

| Browser | System Audio | Mic Audio |
|---|---|---|
| Chrome 74+ | ✅ via getDisplayMedia | ✅ |
| Edge (Chromium) | ✅ | ✅ |
| Firefox | ❌ (no system audio) | ✅ mic only |
| Safari | ❌ | ⚠️ limited |

Chrome is strongly recommended for full system audio capture.

## Privacy

All recordings are stored **only in your browser's IndexedDB**. Nothing is uploaded to any server.
