# Ember & Tide — Duel of the Two Courts

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/ZKCLJW/card-game-dec17-makefun/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/ZKCLJW/card-game-dec17-makefun/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

An original card duel built for the make.fun "Make the best card game"
competition. Queen Nerissa of the Tide Court has dammed the strait and
extinguished the harbour beacons; you command the Ember Court against her.

## How to play

Open `game/index.html` in a desktop browser — no build step, no network.

- Both heroes start at **30 life**. Reduce Queen Nerissa to 0 before she
  floods your hall.
- Spend **mana gems** (◆) to play cards from your hand; your mana grows by
  one each round, up to 10.
- Click a **glowing minion**, then click its target — an enemy minion or
  the Queen herself. Enemy **Guards** must be fought first.
- **Charge** minions attack the turn they arrive; others wait a round.
- Spells scorch, rally, heal, and draw. An empty deck bites back with
  escalating fatigue damage.
- Keys: `1`–`8` play a card, `Enter` ends your turn, `Esc` cancels a
  selection.

The Queen plays her own 20-card Tide deck with simple heuristics: she
develops her board greedily, holds her wave spell until it matters, trades
up into your threats, and goes for lethal when she sees it.

## Layout

- `game/index.html` — the whole game (markup, styles, rules, AI, WebAudio
  sound effects; no assets, no libraries).
- `screenshots/` — real renders of the game: title, mid-duel, victory,
  defeat.
- `main.ts` — Node 22 entry point that copies `game/` and `screenshots/`
  to the output directory and writes `dossier.json` via the kit's
  vendored `vendor/makefun-game.ts` (unchanged).
- `shots.json` — the screenshot staging queries (`?shot=title|play|win|lose`).

MIT licensed. All names, cards, art direction, and code are original.
