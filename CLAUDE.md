# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Asteroids clone in plain HTML5 Canvas and ES6+ JavaScript. No framework, bundler, dependencies or `package.json`; there is no build step, linter or test suite.

UI text, code comments and the README are in Spanish; identifiers are in English.

## Running

Open `index.html` directly in a browser, or serve it at `http://localhost:3000`:

```bash
npx serve .
```

`game.js` is loaded as a classic script, not a module, so opening the file directly works. Introducing `import`/`export` would break that.

## Architecture

All game logic is in `game.js`; `index.html` only provides the canvas and page styling. The 800×600 size is set in both places (`W`/`H` and the canvas attributes), so keep them in sync.

- **Loop**: `loop` runs on `requestAnimationFrame`, calling `update(dt)` then `draw()`. `dt` is in seconds, capped at 0.05. Movement and timers scale with `dt`, except the ship's `DRAG`, which is applied once per frame and so depends on frame rate.
- **State machine**: the global `state` is `'playing'`, `'dead'` (2 s pause before respawn) or `'gameover'`. `update()` handles the last two with early returns, so anything that must keep moving in those states has to be updated in those branches too.
- **Entities**: `Ship`, `Asteroid`, `Bullet`, `Particle` and `PowerUp` share an informal interface: `update(dt)`, `draw()` and a `dead` flag. They live in global arrays; code marks them `dead` and `update()` filters them out. A new entity type needs an array reset in `initGame()` (and in `nextLevel()` if it should not carry over), plus update, filter and draw calls.
- **Shooting**: `ship.tryShoot()` only starts a burst; `ship.updateBurst(dt)` returns the bullets due each frame (`BURST_*` constants).
- **Power-up (triple shot)**: `maybeDropPowerup()` runs on every asteroid kill. One drop per level is guaranteed at kill number `dropKill`, drawn in `spawnAsteroids()` from the first 60% of the level's `count * 7` kills; other kills have a `POWERUP_CHANCE` of dropping one. If asteroid splitting changes, update that `7`.
- **Input**: `keys` holds continuous state (rotate, thrust); `pressed(code)` is for one-shot actions (shoot, restart) and consumes the press when read. Both use `e.code`.
- **Space is toroidal**: the ship, bullets, asteroids and power-ups go through `wrap()`; particles do not. Collisions are circle checks with `dist()`, which does not account for wrapping across edges.
- **Asteroid sizes**: 3 = large, 2 = medium, 1 = small. `size` indexes the `RADII`, `SPEEDS` and `POINTS` arrays (index 0 unused).
