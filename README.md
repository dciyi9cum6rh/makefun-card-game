# Emberfall Duels

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/dciyi9cum6rh/makefun-card-game/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/dciyi9cum6rh/makefun-card-game/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

An original, offline card game for the make.fun bounty
"Make the best card game" (`best-card-game-20261218-0000`).

You are the Lantern Keeper, duelling the Warden of the Hollow Court.
Both sides start at 20 life. Each turn your energy grows by 1 (max 8)
and refills; spend it to play creature cards, then attack with creatures
that have rested a turn. Guard creatures must be attacked first.
Ember ♥ burns, Tide ♠ draws, Thorn ♣ guards, Star ♦ strikes hard.
Reduce the Warden to 0 life to win; if you fall to 0, you lose.

## Play

Open `game/index.html` in a desktop browser. No network, no build step.
Mouse: click a glowing card to play it, click a glowing creature then a
target to attack. Keyboard: `1`–`7` play a card, `Space` end turn,
`R` restart, `Esc` cancel attack.

## Layout

- `game/index.html` — the complete game (single static file)
- `main.ts` — Node 22 entry point; copies `game/` and `screenshots/` to
  the output directory and writes `dossier.json`
- `screenshots/` — title, table, victory and defeat renders
- `vendor/makefun-game.ts` — copied from the bounty kit unchanged

## License

MIT — see `LICENSE`.
