# Spotify Clone

Models Used for building - KIMI and Deepseek flash models provided via FreeBuff

Testing out Freebuff 
A self-contained, dependency-free Spotify-style web app — everything lives in a single `index.html` (HTML + CSS + vanilla JS inlined). Open it in any browser; no build step, no install.

## Features

- **Full Spotify layout** — sidebar (Home / Search / Your Library with Playlists–Artists–Albums filters), topbar navigation, content area, and the bottom player bar.
- **Working player** — play/pause, next/prev, seekable progress bar, volume + mute, shuffle, and repeat (off/all/one). Falls back to a Web Audio synth engine if a stream fails, so playback always works.
- **Your own music** — drag-and-drop (or click-to-upload) MP3/M4A/AAC/FLAC/OGG/WAV files. Tags (title, artist, album, genre) and embedded cover art are read from the files and stored in IndexedDB, so your library survives reloads.
- **Internet streaming** — a Stream view that searches and plays live audio from keyless public sources:
  - **Tracks • 30-sec previews** — Apple's iTunes Search API: type almost any artist (typos tolerated) and get real tracks, artwork, and playable previews.
  - **Full songs • Internet Archive** — full-length public-domain / Creative Commons music.
  - **Live radio** — stations from radio-browser.info, grouped by genre, with a pulsing LIVE indicator while playing.
  - **YouTube** — probes public Invidious/Piped instances for full-length playback where reachable; degrades gracefully otherwise.
- **Details** — heart-to-like with localStorage persistence, equalizer animation on the playing row, keyboard shortcuts (Space, ←/→, ↑/↓, Ctrl+←/→, M), Media Session integration for OS media keys, and procedurally generated cover art per album.
- **Spotify-style ads** — after a few web-track plays, a styled ad card with progress bar appears and auto-dismisses (your imported library stays ad-free).

## Usage

```bash
# Just open it
open index.html

# Or serve it (any static server works)
python3 -m http.server 8080
```

## Notes

- All music sources are **keyless** — no API keys are required or stored. `index.html` contains no secrets.
- Streamed sources are for demo purposes: iTunes previews are 30 seconds, and Internet Archive hosts public-domain/CC audio. Full-length commercial catalog streaming requires real platform credentials (e.g. Spotify Web Playback SDK).
- Built for fun and learning — not affiliated with or endorsed by Spotify.
