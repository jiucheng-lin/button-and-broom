# Button & Broom

[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125) [![rank](https://make.fun/badge/best-curling-game-20261228-2125/jiucheng-lin/button-and-broom/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125) [![reward](https://make.fun/badge/best-curling-game-20261228-2125/jiucheng-lin/button-and-broom/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

An original curling game built for make.fun's **"Make the best curling game"**.

Three ends against "the Skip", four stones a side, on a moonlit sheet drawn
and synthesised entirely in code — no image, font or audio files, no network
requests. It plays offline in a desktop browser from static files.

## How to play

- **Mouse / ← →** aim, **wheel / ↑ ↓** set weight (guard / draw / takeout),
  **Q / E** set the turn. The dotted line previews the curling path.
- **Enter** or the button delivers. While your stone slides, **hold Space**
  to sweep: sweeping carries it farther and holds its line.
- Real curling physics: pebble friction, a break that grows as the stone
  slows, stone-on-stone collisions and takeouts, guards, and stones that
  leave the sheet are removed.
- The Skip draws, guards and takes out with human error. Closest stone
  scores, every stone nearer than the opponent's best counts, and the
  hammer passes to the side that did not score.
- **M** mutes the synthesised ice-and-granite audio, **R** restarts.

## Layout

- `game/index.html` — the whole game: ice renderer with camera that follows
  the stone, physics, AI skip, scoring, HUD and WebAudio sound.
- `screenshots/` — four real renders (title, aiming, sweeping, scoring;
  `?shot=title|aim|slide|score`).
- `main.ts` — Node 22 entry point; copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` via `vendor/makefun-game.ts`
  (the kit library, unchanged).
- `serve.ts` — tiny static server for local play:
  `node serve.ts`, then open http://localhost:8080.

## Run

Open `game/index.html` in a desktop browser, or run `node serve.ts`.
No build step, no dependencies, no network.
