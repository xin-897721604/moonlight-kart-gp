# Moonlight Kart GP

A tiny top-down kart racer in a single HTML file — no build step, no dependencies.
Open `game/index.html` in any modern browser to play, on desktop or phone.

## How to play

You are the yellow kart ("You") on a 6-kart grid. Race 3 laps against 5 AI
rivals (Pip, Nova, Bibi, Koko, Momo) and finish first.

- **Desktop:** `↑` / `W` accelerate, `↓` / `S` brake & reverse,
  `←` `→` (or `A` / `D`) steer, `Space` use item.
- **Phone / touch:** hold the on-screen ◀ ▶ buttons to steer, ▲ to accelerate,
  ▼ to brake, and 🚀 to use your item.
- Drive through the golden **? item boxes** to pick up a 🚀 Boost, then fire it
  for a burst of speed (watch for the flame behind your kart).
- Going off-track onto the grass slows you down, so hug the racing line.
- The HUD shows your lap, live position, held item, and race time.
  Cross the chequered line after lap 3 to finish; hit **↻ Restart race** to go again.

## Tech

Pure HTML / CSS / JavaScript on a `<canvas>`. The track is a closed
Catmull-Rom loop; AI karts steer toward a look-ahead point on the centreline
with per-driver skill variation, and lap/position tracking uses progress
along the centreline samples. Everything is drawn procedurally — no image
or audio assets, and the page makes no network requests.

## Repository layout

- `main.ts` — hand-in program: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` (Node 22, standard library only).
  Local check: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
- `vendor/makefun-game.ts` — the make.fun kit library, unmodified
- `game/index.html` — the complete game (single file)
- `screenshots/` — gameplay captures (start grid, mid-race, boost, finish);
  the first by name is the cover
- `LICENSE` — MIT
