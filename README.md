# Sunset Speedway — Drift Kart Grand Prix

[![Competition](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![Rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/chuen4802-rgb/kart-racer-416/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![Reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/chuen4802-rgb/kart-racer-416/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

A complete, original kart racer in a single HTML file: vanilla JavaScript and
Canvas, no libraries, no network requests, no external fonts or assets. Eight
karts line up on a sunset circuit of sweeping bends, an infield pond, a
grandstand and autumn trees — drift through the corners to charge your boost,
grab the floating `?` boxes, and be first across the line after 3 laps.

![Cover](screenshots/1-cover.jpg)
![Racing](screenshots/2-play.jpg)
![Drifting](screenshots/3-drift.jpg)
![Results](screenshots/4-end.jpg)

## How to play

You start 4th on the grid against seven AI rivals (Mia, Leo, Zoe, Max, Ivy,
Sam and Nova), each with their own pace, racing line and item habits. Pick a
difficulty on the menu — **Cruise**, **Pro** or **Legend** — then race 3 laps.
Grass and run-off aprons slow you down, tyre walls bounce you back, and a
gentle rubber-band keeps the pack honest without making it unbeatable. The
results screen shows the full finishing order, times and your best lap.

### Controls

| Input | Action |
|---|---|
| `W` / `↑` | Accelerate |
| `S` / `↓` | Brake / reverse |
| `A` `D` / `←` `→` | Steer |
| `Shift` (hold while steering) | Drift — release to fire the charged boost |
| `Space` / `E` | Use item |
| `P` / `Esc` | Pause |
| `R` | Restart race |
| `M` | Mute |
| Mouse | Menu buttons and difficulty select |

### Items

Drive through a `?` box to pick up a random item (the pool depends on your
position — leaders get defensive tools, the back of the pack gets comebacks):

- **Turbo Pepper** — a fiery burst of speed.
- **Slime Slick** — drop a slippery puddle behind you; anyone who touches it spins out.
- **Foam Rocket** — a homing rocket that hunts the kart ahead of you.
- **Bubble Shield** — eight seconds of invulnerability.
- **Static Storm** — lightning slows every rival on track.

### On-screen

Live position and lap counter, race timer and best lap, a full standings
board, a minimap with every kart, a speedometer, the drift-charge nitro bar,
and your current item slot. All sound — engine, pickups, boosts, collisions,
countdown, fanfare and the background bassline — is synthesised live with
WebAudio; nothing is sampled.

## Running it

The game is the `game/` folder of plain static files. Any of these work:

```sh
node serve.ts            # serves game/ at http://localhost:8080
```

or simply open `game/index.html` in a desktop browser — it runs fully offline.

To build the submission dossier (copies `game/` and `screenshots/` and writes
`dossier.json`):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Screenshot poses

Deterministic poses of real game states (fixed seed, real physics simulated
into place) are available via query string:

- `?shot=cover&seed=7` — title menu over the starting grid
- `?shot=play&seed=7` — lap 2, mid-pack, Foam Rocket in hand
- `?shot=drift&seed=7` — full drift charge, rocket away, slime on track
- `?shot=end&seed=7` — Grand Prix victory results table

`shots.json` maps each pose to its file in `screenshots/`.

## Layout

```
game/index.html   the whole game (track spline, physics, AI, items, HUD, audio)
screenshots/      4 real rendered screenshots, first is the cover
shots.json        deterministic screenshot poses
serve.ts          tiny static server for local play
main.ts           builds the submission dossier
vendor/           vendored make.fun dossier library
LICENSE           MIT
```

## Tech notes

- The circuit is a closed Catmull-Rom spline; progress, laps, rankings,
  off-track detection and the minimap all derive from arc-length along it.
- Arcade velocity model with lateral grip; drifting trades grip for charge.
- Scenery (kerbs, grandstand, billboards, tyre stacks, trees, pond) is
  pre-rendered once to an offscreen canvas; karts, particles and HUD draw
  per frame at a fixed 120 Hz physics substep.
- Seeded RNG (`?seed=`) makes races and screenshot poses reproducible.

MIT licensed. All names, artwork and sounds are original.
