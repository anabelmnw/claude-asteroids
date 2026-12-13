# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

Plain HTML5 canvas game: no build, no bundler, no dependencies, no linter, no tests. Open `index.html` in a browser, or serve locally with `npx serve .` (http://localhost:3000). The demo is hosted on GitHub Pages.

## Architecture

All game logic lives in `game.js`, loaded via a plain `<script>` tag from `index.html` (no modules; everything is global).

- **World**: fixed 800x600 canvas (`W`, `H`). The space is toroidal: entities use `wrap()` to reappear on the opposite edge.
- **Input**: `keys` (held) and `justPressed` (single-frame) maps keyed by `KeyboardEvent.code`, read through `pressed(code)`.
- **Entities**: classes `Bullet`, `Asteroid`, `Ship`, `Particle`. Asteroid size is 1-3 (3 = large) and indexes the parallel tables `RADII`, `SPEEDS`, `POINTS` (index 0 is unused). Destroyed asteroids split into the next smaller size.
- **State**: module-level globals (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`) reset by `initGame()`; `state` is `'playing' | 'dead' | 'gameover'`, with `deadTimer` for respawn delay.
- **Loop**: `loop(ts)` computes a delta time (`lastTime`) and calls `update(dt)` then `draw()`; all movement is dt-based.

## Notes

- README and code comments are in Spanish; keep that convention.
- The only power-up is Triple Shot (`PowerUp` class): a pickup dropped after a random number of asteroid hits, activatable once per level (`resetPowerUp()`), lost on death.
- The shooting star was removed from the game, but the README description still mentions it (stale).
