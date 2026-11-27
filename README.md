# YouTube Music Ambient Lighting & Glassmorphism

A lightweight Manifest V3 browser extension for **YouTube Music** (`music.youtube.com`) that adds a soft, dynamic full-window ambient glow extracted from the currently playing song's album art, paired with frosted glassmorphism across the player UI.

## Features

- **Dynamic Album Art Color Extraction:** Samples colors directly from the active track's cover art using an offscreen Canvas 2D pipeline (with a harmonic fallback palette if artwork is unavailable).
- **Soft Organic Motion:** Subtle GPU-composited drifting glow spheres behind the interface.
- **Playback-Scoped Glassmorphism:** Applies frosted glass panels to the top bar, left sidebar (including Shadow DOM components), bottom player bar, queue panel, and Home shelves **only while music is actively playing or the player is open**—leaving the idle Home page native.
- **Live Controls Popup:** Toggle the ambient effect (with smooth fade-in/fade-out), toggle gentle drift motion, and adjust blur spread and glow brightness in real time.

## Installation (Chrome / Brave / Edge)

1. Download this repository (**Code → Download ZIP**) and extract it to a permanent folder on your computer (or download the `.zip` from **Releases** and extract it).
   > Make sure `manifest.json` is directly inside the folder you select.
2. Open your browser's extensions page:
   - **Brave:** `brave://extensions`
   - **Chrome:** `chrome://extensions`
   - **Edge:** `edge://extensions`
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the extracted folder.
5. Open or refresh [music.youtube.com](https://music.youtube.com) and play any track.

## Project Structure

```text
├── manifest.json                 # Manifest V3 extension configuration
├── icons/                        # Extension icons (16, 48, 128px)
└── src/
    ├── content/
    │   └── ambient-engine.js     # Playback detection, color extraction, Shadow DOM styling
    ├── styles/
    │   ├── ambient.css           # GPU-composited ambient glow backdrop & drift animations
    │   └── glassmorphism.css     # Playback-scoped frosted glass UI overrides
    └── popup/
        ├── popup.html            # Settings popup UI
        ├── popup.css             # Settings popup styling
        └── popup.js              # Settings persistence & instant tab messaging
```

## License

MIT License — see [LICENSE](LICENSE).
