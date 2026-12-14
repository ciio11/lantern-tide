# Lantern Tide

[![make.fun](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/ciio11/lantern-tide/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/ciio11/lantern-tide/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)

Entry for the make.fun bounty [Make the best fishing game](https://make.fun/bounty/best-fishing-game-20261213-1200) ($100, 50 places).

A complete, original fishing game that plays offline in a desktop browser from its own files. One pier at dusk, one lantern, and a cutaway sea so you can watch the fish circle your bait below the surface before it strikes.

## How to play

Open `game/index.html` in a desktop browser. No network, no build step, no dependencies.

- **Cast** — hold Space (or press-and-hold the water / cast button) to charge power, release to throw. Near casts land in the shallows; full power reaches the deep, where the rare fish live.
- **Hook** — a fish circles your bobber underwater. When the **!** flashes, tap Space inside the window. Too early and you yank the bait away; too late and it slips off.
- **Reel** — hold to reel the fish in, but watch the line-tension bar: when the fish surges, let go or the line snaps. Stronger species surge harder and run farther.
- **Basket, log & shop** — every catch is counted in the basket and catch log with species, rarity, weight and coin value. Sell the basket, then spend coins in the tackle shop on rod, braided line, glow lure and pier lantern upgrades (5 levels each).
- **Fish book & season goal** — 12 original species from Pebble Minnow to the Old Man of the Pier, tracked in a collection book with counts and best weights. Days pass (18 casts each), weather changes bite speed and rarity, and the season goal tracks coins earned and fish caught.
- **Controls** — Space hold/tap, ←/→ move along the pier, S sell, B shop, L log, M sound. Synthesized WebAudio sound effects, no audio files.

## Layout

- `game/index.html` — the whole game (HTML + CSS + JS, single file, zero external resources)
- `main.ts` — Node 22 entry program: copies `game/` and `screenshots/` to `/output` and writes `dossier.json`
- `vendor/makefun-game.ts` — the kit's library, copied unchanged
- `screenshots/` — real renders of the game (reeling a lanternfish, the bite flash, a legendary catch card, the tackle shop)
- `shots.json` — the screenshot queries (`?shot=cover|bite|catch|shop`, deterministic staged states of the real game)
