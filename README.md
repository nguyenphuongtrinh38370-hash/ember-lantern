# Ember Lantern

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/nguyenphuongtrinh38370-hash/ember-lantern/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/nguyenphuongtrinh38370-hash/ember-lantern/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)

An original roguelike deckbuilder for the [make.fun "Make the best roguelike deckbuilder game" bounty](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600).

You are Wren, a lamplighter descending the Sunken Stair to silence the
Sunken Choir — the drowned candles singing at the bottom of the world.
Every run is a new map of rooms: fights, elites, rest fires and hidden
caches, ending in a boss. Every fight is a hand of cards against enemies
who show you exactly what they plan to do next.

## How to play

Open `game/index.html` in a desktop browser (Chrome recommended), or serve
the folder with `node serve.ts` and open http://localhost:8080. No network,
no install, no external assets — all art is drawn on canvas, all sound is
synthesized with WebAudio.

- **Play a card** — click it, or press keys 1–7 (click an enemy first to aim at it)
- **End turn** — E, or the End Turn button
- **View deck** — D · **Mute** — M · **Close a panel** — Esc
- **Start / play again** — Enter or click

The top of a fight shows your energy, your HP and block, and the draw and
discard piles. Above each enemy hangs its intent — Attack, Heavy, Guard,
Kindle or Gloom Hex — so you can plan before it lands. Burn ticks down
enemies turn by turn; the Hex leaves you Weak. Win a room, take one of
three new cards, heal a little, and pick your next room on the map. Rest
fires heal you or let you burn a card out of your deck. Beat the Sunken
Choir and the run is yours.

## Files

- `game/index.html` — the page: one canvas, one module script
- `game/src/main.js` — boot, frame loop, clicks, keys, screens
- `game/src/world.js` — the run: map, rewards, rest, treasure, victory, defeat
- `game/src/combat.js` — the fight: turns, energy, hand, piles, statuses
- `game/src/map.js` — the Sunken Stair: rows of rooms and their links
- `game/src/cards.js` — card instances and the deck piles
- `game/src/enemies.js` — enemy instances and intent planning
- `game/src/render.js` — everything drawn: title, map, combat, cards, creatures
- `game/src/shots.js` — screenshot scenes: real games played by an autopilot
- `game/src/input.js` — keyboard and mouse, read as one state
- `game/src/audio.js` — synthesized card, hit, burn and victory sounds
- `game/src/config.js` — every tuning number, card, enemy and colour
- `game/src/random.js` — a small seeded generator and helpers
- `main.ts` — the hand-in: copies `game/` and `screenshots/` to `/output`
  and writes `/output/dossier.json` with the vendored make.fun library
- `vendor/makefun-game.ts` — the kit's library, unchanged
