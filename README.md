# Comet Cove Grand Prix

[![make.fun competition](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=comet-cove-grand-prix)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/boom0936521977-cmyk/comet-cove-grand-prix/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=comet-cove-grand-prix)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/boom0936521977-cmyk/comet-cove-grand-prix/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=comet-cove-grand-prix)

A complete, original kart racer that plays offline in a desktop browser
from its own static files. Eight karts line up on a seaside grid under
the Comet Cove gantry; three laps later, one of them lifts the Comet Cup.

## The race

- **A real circuit** — a closed spline track around a palm island, with
  red-and-white kerbs, a chequered start/finish strip, off-road grass
  that drags you down, and a live minimap with every kart on it.
- **Eight racers, honest places** — you start 4th on the grid against
  seven AI drivers (Momo, Pip, Zuzu, Bram, Nixie, Toto, Vera) who pick
  their own lanes, brake for hairpins, use items and recover from
  spins. Places come from unwrapped track progress, so the standings
  board, lap counter and finish order never lie.
- **Items worth grabbing** — drive through a `?` box for a starfruit
  boost, a banana peel to drop behind you, or a bubble shield that
  eats one peel. What you roll depends on where you are running:
  leaders get defence, tail-enders get speed.
- **Drift to win** — hold Shift through a corner to charge a drift
  boost, release to fire it. Kart-to-kart bumps, spin-outs, countdown
  lights, lap banners, best-lap timing and a full results sheet.
- **All drawn and sung in code** — canvas art (palms, umbrellas, sea)
  and synthesised sound; no assets, no network requests.

## Play

Open `game/index.html` in a desktop browser, or serve the folder:

```
node serve.ts   # then open http://localhost:8080
```

↑/W accelerate, ↓/S brake, ←/→ steer, Shift drift, E use item.
Mouse works too: hold to accelerate, move to steer, click to fire an
item. P pauses, M mutes, R restarts. Pick your kart colour on the
title screen, then cross the finish first over 3 laps.
