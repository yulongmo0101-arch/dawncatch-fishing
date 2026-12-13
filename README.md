# Dawncatch — a tiny fishing odyssey

An original, complete fishing game in a single self-contained `index.html`.
Open it in any desktop browser — no server, no build step, no network.
All art is drawn procedurally on canvas; there are no external assets.

## How to play
1. **Cast** — press SPACE / click, then lock the oscillating power meter.
   Landing in the gold zone is a *perfect cast*: rarer fish, bonus XP.
2. **Wait** — the bobber drifts, ripples spread, a fish shadow circles.
   Press too early and you scare it off.
3. **Strike** — when the "!" appears you have a short reaction window.
4. **Reel** — hold SPACE to reel, release to ease off. Keep the marker
   inside the moving green zone to reel fast without building tension;
   max out tension and the line snaps. Rarer fish fight harder and faster.
5. **Collect & grow** — every catch pays coins and XP by species, rarity
   and weight. Spend coins in the Tackle Shop, fill the Fish Dex.

## Systems
- **16 species** across 4 rarities (Common / Rare / Epic / Legendary),
  each with its own weight range, value and home waters.
- **3 fishing spots** with distinct palettes and species tables:
  Mirror Lake (dawn), Ember Coast (sunset), Aurora Fjord (aurora night).
  Later spots unlock with coins and hold pricier fish.
- **Progression**: angler levels + XP bar; 3 upgrade lines × 4 tiers
  (rod = wider sweet spot & faster reel, bait = faster bites & rarer fish,
  line = slower tension build-up), each mechanically meaningful.
- **Fish Dex**: collection tracker with per-species catch count and
  personal-best weight; uncaught species show as silhouettes.
- **Economy**: coins from catches fund upgrades and travel — a full
  catch → earn → upgrade → rarer catch loop.
- **Persistence**: progress auto-saves to `localStorage`.
- **Ambience**: animated sky gradients, sun glow and water reflection,
  drifting birds, ripples, splash particles, swaying reeds, aurora ribbons.

## Originality
Original title, species names (Sunperch, Glass Eel, Old King Carp,
Phoenix Marlin, The Leviathan…), locations, art direction and code.
The hold/release tension-reeling mechanic with a moving sweet-spot zone
is the core skill test, layered on cast-timing and strike-reaction.

## Structure
- `index.html` — the entire game (HTML + CSS + JS, ~22 KB, offline).
- `screenshots/` — real captures: cast power meter, reeling fight,
  legendary catch card, tackle shop at Ember Coast.

## Controls
SPACE or mouse: cast / strike / hold-to-reel. Tabs on the right switch
between Fish Dex and Tackle Shop.
