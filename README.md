# TETRIS

A classic falling-blocks game in a single, self-contained HTML file: dark theme, lime-green accent, subtle CRT scanlines. No build step, no libraries; just open it in a browser.

**Live:** https://droogia.github.io/tetris/

![Screenshot](tetris.png)

## Features

- Standard 10 × 20 playfield with the seven tetrominoes (I, O, T, S, Z, J, L), each in its own colour with a bevelled block look
- **Ghost piece** showing where the current piece will land
- **Next** piece preview
- Simple wall kicks when rotating against a wall or other blocks
- Score, lines, level (with a progress bar to the next level) and high score
- High score kept in the browser (`localStorage`, key `tetris_hi`)
- Pause / Resume and Restart buttons, start and game-over overlays

## Controls

| Key | Action |
|---|---|
| ← → | Move left / right |
| ↑ or Z | Rotate (clockwise) |
| ↓ | Soft drop |
| Space | Hard drop |
| P | Pause / resume |

## Scoring and levels

| Event | Points |
|---|---|
| 1 line | 100 × level |
| 2 lines | 300 × level |
| 3 lines | 500 × level |
| 4 lines (Tetris) | 800 × level |
| Soft drop | 1 per row |
| Hard drop | 2 per row |

- The level goes up every **10 lines**.
- Gravity starts at one row per 1000 ms and gets 85 ms faster per level, down to a minimum of 80 ms.
- Pieces are picked purely at random (no 7-bag).

## Files

| File | Purpose |
|---|---|
| `tetris.html` | The game (HTML, CSS and JavaScript in one file) |
| `index.html` | Helper that redirects to `tetris.html`, so the GitHub Pages root URL works |
| `favicon.ico` | Browser tab icon |
| `tetris.png` | Screenshot used in this README |

## Running locally

Download `tetris.html` (and `favicon.ico` if you want the icon) and open it in any modern browser. The fonts (Share Tech Mono, DM Sans) load from Google Fonts; offline the page falls back to the system monospace / sans-serif fonts and still works.

## Tuning

The main constants are at the top of the script in `tetris.html`:

- `COLS`, `ROWS`, `CELL`: board size and cell size in pixels
- `COLORS`: piece colours
- `SCORE_TABLE`: points for 0–4 cleared lines
- `LINES_PER_LEVEL`: lines needed to level up
- `levelToInterval()`: gravity speed per level
