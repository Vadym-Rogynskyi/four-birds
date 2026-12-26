# Four Birds

Four birds sing a phrase and you sing it back. A memory game where every bird has its own real-sounding call.

**Live site:** https://vadym-rogynskyi.github.io/four-birds/

![Screenshot of Four Birds](cover.jpg)

## What it does

- Bird calls synthesized from scratch, no recordings
- Three modes: follow, reverse and duet
- Phrases that grow into actual tunes
- Color, position and sound cues so nobody is left out
- Best scores for each mode

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
