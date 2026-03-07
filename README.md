# aveksana-teaser-deck

## Core deck small video clip

Use `core-deck-video.html` to export a **small video clip** from the core deck narrative.

- Output: `aveksana-core-deck-small-clip.webm`
- Format: 720p WebM (VP8), low bitrate for compact size
- Duration: ~8 seconds

### Run locally

```bash
python3 -m http.server 8000
```

Then open:

- `http://localhost:8000/index.html` (full deck)
- `http://localhost:8000/core-deck-video.html` (small clip generator)
