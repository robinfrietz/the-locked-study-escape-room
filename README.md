# The Locked Study — an escape room game

[![make.fun](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/robinfrietz/the-locked-study-escape-room/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/robinfrietz/the-locked-study-escape-room/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)

You wake locked in a scholar's study with five minutes before the caretaker
returns. **The Locked Study** is a point-and-click escape room in one static
HTML file: search the rug, drawer, painting and safe, chain four clues
together, and unlock the door with the golden key. No assets, no network,
no build step — the whole room is CSS and vanilla JavaScript.

![The locked study](screenshots/2-room.jpg)

## How to play

Open `game/index.html` in a desktop browser (or serve `game/` statically).
Click objects to search them, use hints at a 15-second cost, and escape
before the timer runs out.

## Layout

- `game/index.html` — the complete game
- `screenshots/` — real renders of the game
- `main.ts` — submission entrypoint: copies `game/` and `screenshots/` to
  `/output` and writes `dossier.json` via `vendor/makefun-game.ts`

MIT licensed.
