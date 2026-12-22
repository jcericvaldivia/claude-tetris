# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No dependencies, no build, no linter, no tests. The README and UI text are in Spanish.

## Running

Open `index.html` directly, or serve statically (`python -m http.server 8000`, `npx serve .`) and visit `http://localhost:8000`.

## Architecture

Three files: `index.html` (static layout: `#board` 300x600 canvas, `#next-canvas` 120x120, HUD spans, `#overlay`), `style.css`, and `game.js` (all logic, loaded as a classic script with `'use strict'`).

`game.js` is a single global-state module (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, ...), re-initialized by `init()` (also the restart button handler).

- **Board/pieces**: `board` is a 20x10 matrix of color indices (0 = empty); `PIECES[i]` and `COLORS[i]` share the same 1–8 index, so a shape's cell values double as its color index. Piece 8 is the 3x3 "tuerca" (nut) with an empty center cell.
- **Game loop**: `requestAnimationFrame` `loop()` accumulates `dropAccum` and gravity-drops when `dropInterval` is reached (`1000 - 90*(level-1)`, min 100, set in `clearLines`). Pause/game over cancel the frame via `animId`.
- **Piece lifecycle**: `lockPiece()` → `merge()` → `clearLines()` → `spawn()`; `spawn()` ends the game if the new piece collides immediately.
- **Input**: single `keydown` listener (arrows, X rotate, Space hard drop, P pause). Rotation is clockwise-only with horizontal kicks `[0,-1,1,-2,2]` in `tryRotate()`.
- **Scoring**: line clears via `LINE_SCORES * level`; soft drop +1/cell, hard drop +2/cell.
- **Rendering**: `draw()` repaints everything each frame (grid, board, ghost at 0.2 alpha via `ghostY()`, current piece); `drawNext()` only runs on spawn.
- **Randomizer**: pure `Math.random` per piece, uniform over all 8 pieces (no 7-bag).
