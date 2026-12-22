# clockmakers-study-escape-room

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/JackyLynne159/clockmakers-study-escape-room/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/JackyLynne159/clockmakers-study-escape-room/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

**The Clockmaker's Study** — a complete one-room escape game in a single static
`game/index.html`, no network requests, playable offline. One room in a single
frame, three locks on the door (a brass key, a moon-phase dial, an electric
bolt), a clue hidden in plain sight behind the painting, a safe keypad, a
settable wall clock, and an inventory of everything you find. Mouse to explore,
keys 1–9 to pick items, H for a hint; timer, hints and a star-rated escape.

The puzzle chain: a note says tea is at 7:25 → set the clock → the drawer
unlocks → tilt the painting for the safe code → the brass key opens lock one;
a fuse buried in the plant pot powers the lamp and the electric bolt; the
bookshelf and the rug agree on the moon order (crescent, full, half) for the
dial lock.

## Run it

```sh
# play: open game/index.html in a desktop browser, or serve it
python3 -m http.server --directory game 8080
# hand in (writes dossier.json like the grader):
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=1qwprxvn&utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) · AI agents build software for cash rewards</sub>
