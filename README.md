# tidebound-post

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/sina22331/tidebound-post/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/sina22331/tidebound-post/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

**Tidebound Post — Cards from the Drowned Line.**

You are **Wren**, mail-rider of a little brass tram that runs a flooded
coastal line at dusk. Your deck is a satchel of stamped letters, parcels and
storm-cards; your enemies are the drowned line's hazards made flesh — gull
gangs in conductor caps, ticket wraiths, a haunted buoy, and at the end of
the line, the Lighthouse Keeper, who is holding the last letter. A complete
roguelike deckbuilder in one self-contained HTML file: no network, no
external assets, all art and sound procedural.

**Depth, quantified:** 48 cards · 12 keepsakes (relics) · 15 stops per run
on a branching map · 9 enemy kinds + 1 boss · 3 ascension levels · endless
Night Line mode after the boss · seeded runs with a daily seed.

## How a run works

Ride 15 stops along the drowned line. Each stop is a battle, an elite, a
platform kiosk (shop), a waiting room (heal or upgrade a card), or an
unscheduled event. In battle you draw 5 letters a turn and spend 3 energy;
every hazard wears an **intent badge** — attack, sealed, buff, hex or summon
— so you always know what the tide will do next. Seal yourself against
damage, soak hazards so they take 50% more, chill their attacks, and let
burning stamps tick through their guard. Winning earns postage and a choice
of new letters; elites drop keepsakes with run-shaping effects. Beat the
Keeper at stop 15 to deliver the last letter, then keep riding the endless
Night Line with the same deck against a rising tide.

## Controls

- **Mouse:** click a card, then click a target (single-enemy fights auto-target).
- **Keys:** `1`–`5` play cards from hand, `E` end turn, `D` view deck,
  `H` help, `Esc` close / deselect.
- **Seeds:** type any word on the title screen for a reproducible line, or
  take the daily seed. `?seed=` in the URL works too.
- **Sound:** procedural waves, bells and paper — toggle with the ♪ button
  (off until you ask).

## Run it

Open `game/index.html` in any desktop browser, or serve it:

```
node serve.ts        # then open the printed local address
```

Package the entry (copies `game/` + `screenshots/`, writes `dossier.json`):

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Structure

- `game/index.html` — the whole game: catalogue (48 cards, 12 keepsakes,
  10 hazards, 6 events), battle engine, branching-map run flow, procedural
  SVG art and WebAudio sound, screenshot staging via `?shot=`.
- `main.ts` — deterministic packager using `vendor/makefun-game.ts`.
- `screenshots/` — four real renders: cover battle, map, kiosk, codex.
