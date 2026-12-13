# BELLDIVER — The Flooded Bell Maze

[![make.fun bounty](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/Nugroho281/belldiver-maze/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)

Entry for the make.fun **Best Maze Game** bounty.

A seeded procedural maze expedition across **5 flooded levels** (15×15 up to
23×23). Ring **3 sunken bells**, steal the **brass key**, open the **locked
gate** and reach the marked **EXIT** before the rising floodwater tops out.

## Play

Open `game/index.html` in any desktop or mobile browser — one self-contained
file, plays fully offline, no assets or dependencies.

- **Move:** arrow keys / WASD, swipe, on-screen d-pad, or tap a neighbouring tile
- **Goal:** ring all 3 bells (+250 each) to unseal the EXIT, take the key
  (+100), open the gate, and escape before the flood timer ends
- **Hazards:** spike traps cost hearts (you have 3); torches widen your
  lantern light for 20 seconds
- **Fog of war:** halls stay dark until explored — the **minimap fills in**
  as you go, marking bells, key, gate and exit
- **Scoring:** every run is **timed and step-counted**; leftover time and
  fewer steps add bonus points across all 5 levels
- `M` mutes the WebAudio chimes, `R` restarts the level, `Enter` advances

## Screenshots

![Title screen over the flooded maze](screenshots/01-title.png)
![Exploring with fog of war, bells and filling minimap](screenshots/02-exploring.png)
![Victory screen after ringing all bells](screenshots/03-victory.png)

## Build / dossier

`main.ts` (Node 22+) copies `game/` and `screenshots/` into
`MAKEFUN_OUTPUT_DIR` (default `/output`) and writes `dossier.json` via the
vendored `vendor/makefun-game.ts` helper.

## License

MIT — see [LICENSE](LICENSE).
