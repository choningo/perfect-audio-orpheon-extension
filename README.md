# Perfect Audio — Orpheon Extension

Multi-source lossless FLAC & 320k studio audio extension for **Orpheon 1.0+** (`id: io.github.choningo-dev.perfect-audio`, by `choningo_dev`).

## Sources
- **Metadata Enrichment**: Deezer Public API + iTunes Search API (resolves missing ISRCs)
- **Tier 1 (Lossless FLAC / Hi-Res)**:
  1. Monochrome / HiFi Instance Adapter (direct FLAC + `dash-flac` MPD)
  2. Qobuz / Generic BitChord Addon Bridge Adapter (up to 24-bit/192 kHz FLAC)
  3. Meting (NetEase) Bridge Adapter (`302` capture + FLAC verification)
- **Tier 2 (Free Studio Fallbacks)**:
  4. JioSaavn (320 kbps AAC via pure-JS DES-ECB)
  5. QQ Music (free-tier studio M4A/MP3, auto-skips VIP/30 s previews)
- **Tier 3 (Optional in Settings)**:
  6. Subsonic / Navidrome personal media server
  7. Piped / Invidious YouTube Audio

## Build, Test & Package

```bash
python scripts/build.py
node tests/unit-check.js
python scripts/pack.py
```

Sideload `extension.zip` in Orpheon via **Settings → Extensions → Install from a package**.
