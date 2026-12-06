# TETRIS

**Version 001.2**

A classic falling-blocks game in a single, self-contained HTML file: dark theme, lime-green accent, subtle CRT scanlines. No build step, no libraries; just open it in a browser.

**Live:** https://droogia.github.io/tetris/

![Screenshot](tetris.png)

## Features

- Standard 10 × 20 playfield with the seven tetrominoes (I, O, T, S, Z, J, L), each in its own colour with a bevelled block look
- **Ghost (shadow) piece** showing where the current piece will land
- **Next** piece preview
- **Options** (saved in the browser):
  - *Next piece*: show the next piece; when off, the box shows a dim blocky `?` (default on)
  - *Shadow block*: show the ghost piece (default on)
  - *Stray squares*: clearing exactly **one** row scatters 2–4 single grey squares at random empty cells in the 3 rows just above the highest block (default off). It works like the blocks an opponent drops on you in the arcade versus modes, but here there is no opponent
- Simple wall kicks when rotating against a wall or other blocks
- Score, lines, level (with a progress bar to the next level) and high score
- High score and options kept in the browser (`localStorage`, keys `tetris_hi`, `tetris_opt_next`, `tetris_opt_ghost`, `tetris_opt_stray`)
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

- `VERSION`: version string shown above the Next box
- `COLS`, `ROWS`, `CELL`: board size and cell size in pixels (45 px)
- `NEXT_CELL`: cell size in the Next preview
- `COLORS`: piece colours
- `SCORE_TABLE`: points for 0–4 cleared lines
- `LINES_PER_LEVEL`: lines needed to level up
- `STRAY_ROWS`, `STRAY_MIN`, `STRAY_MAX`: how many rows above the stack the stray squares can land in, and how many are added
- `levelToInterval()`: gravity speed per level

## Changelog

- **v001.2**: *Stray pieces* replaced by *Stray squares*: single grey squares scattered in the 3 rows above the stack
- **v001.1**: drop points (soft/hard drop) now update the score and high score immediately; version shown above the Next box; everything 50 % bigger; Next piece / Shadow block / Stray pieces checkboxes; Space and arrows keep controlling the game after clicking a button or checkbox
- **v001.0**: first version
