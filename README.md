# FLETCHLY

A minimal, offline-first mobile music player built with vanilla HTML, CSS, and JavaScript — zero external frameworks, fonts, or CDN dependencies.

## Features
- Import local audio files (multi-file, folder picker, or drag-and-drop)
- Pure-JS metadata & embedded artwork parser (ID3v2.2/2.3/2.4, ID3v1, FLAC Vorbis/PICTURE, basic MP4/M4A) with geometric SVG fallback sleeves
- Play, pause, previous, next, seek bar with timestamps/remaining time, Up Next queue, shuffle, and repeat (`Off` / `All` / `One`)
- Live Web Audio API + Canvas visualizer (`Bars`, `Wave`, `Radial`, `Off`) reacting to real FFT & time-domain audio data
- Searchable library, sorting, filters (`All`, `Favorites`, `Recent`), favorites with undo, and full playlist creation/management
- In-app volume slider (`GainNode`) and mute toggle
- Persistence via `localStorage` and optional IndexedDB offline audio/artwork caching
- Media Session lock-screen controls (best over HTTPS / localhost), swipe gestures, and `prefers-reduced-motion` support

## Usage
Open `index.html` via GitHub Pages (HTTPS recommended for Android Chrome lock-screen controls and persistent IndexedDB caching), or download `index.html` directly to your phone.

## Browser Limitations
- In-app volume adjusts gain from `0–100%` relative to your phone's hardware media volume.
- Audio codec support depends on your Android browser engine.
- Offline caching uses IndexedDB with soft caps (`45 MB` per file / `260 MB` total); private mode or site-data clearing removes cached audio.
