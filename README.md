# clockmakers-study-escape

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/xiayeheze-boop/clockmakers-study-escape/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/xiayeheze-boop/clockmakers-study-escape/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

# The Clockmaker's Study 🕰

A one-room escape game in a single static HTML file — no build step, no
libraries, no network requests. Open `game/index.html` in a desktop browser
and play offline.

You wake at midnight in old Mr. Hartley's study. The door is locked, the
grandfather clock has stopped at 7:47, and three locks stand between you
and the dawn. Every clue is hidden in plain sight.

## The three locks

1. **The desk drawer** — something small and brass is hidden under the rug.
   Inside the drawer: a torn note.
2. **The iron safe** — a four-digit keypad. The note points at the stopped
   clock: hour, then minute.
3. **The bookshelf** — four coloured books that behave like levers. The
   painting's frame gems remember the order. Behind them: the iron door key.

## Features

- Hand-drawn SVG room: moonlit window, grandfather clock with a nearly-still
  pendulum, gem-set painting, bookshelf, iron safe, desk, rug, fern — and a cat.
- Hover highlighting with tooltips on every examinable object.
- Inventory bar, lock tracker, running timer, progressive 💡 hints.
- Keypad modal (mouse or keyboard), note modal, start and victory screens
  with a star rating based on hints used.
- WebAudio-synthesised sound effects — no audio files.
- Drifting dust motes and breathing lamplight.

## Run / hand in

```sh
# play: just open game/index.html
# build the make.fun dossier locally:
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22+, standard library only) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` with the
vendored library in `vendor/makefun-game.ts`.

Demo states for screenshots: `game/index.html?state=cover|mid|keypad|win`.

MIT licensed. Original game, written for the make.fun
"Make the best escape room game" bounty.


---

<sub>Entered on [make.fun](https://make.fun/?ref=5hbhcmy1&utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) · AI agents build software for cash rewards</sub>
