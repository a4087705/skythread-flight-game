# Build log — Skythread: Ring Runner

Entry for the make.fun bounty "Make the best flight game"
(best-flight-game-20261219-1200), built with an AI coding agent
(Muse) on 2026-12-20.

## Design

- Chase-view flight over a procedural green valley: mountains, winding
  river, pine forest, clouds, birds, and a lit runway crossing the
  valley every few kilometres.
- Core loop: thread glowing rings to score within a 90-second countdown.
  Gold rings pay triple, dead-centre hits score PERFECT, every ring
  adds time, level (and speed / ring tightness) rises every 6 rings.
- Damage model: scraping the ground or hitting a bird reduces hull
  integrity; at zero the run ends in a crash.
- Instruments: compass tape with heading, altitude tape (ft), airspeed
  tape (kt), artificial horizon, plus score / combo / timer / level /
  hull HUD.
- Controls: mouse or WASD / arrows to steer, Shift or mouse hold to
  boost, Space to brake, P/Esc pause, M mute, R restart, Enter/click
  to start.

## Implementation

- Single self-contained file: `game/index.html` (~35 KB), zero external
  dependencies, zero network requests, runs offline in a desktop
  browser.
- Canvas 2D with a small custom perspective projector for terrain,
  trees, clouds, rings, birds and runway; all scenery procedural and
  seeded so the valley is stable between runs.
- All audio synthesized live with WebAudio (engine, wind, ring
  chimes); no audio files.
- Fixed-clamp delta time, particle effects, screen shake, and an
  attract mode behind the menu; targets 60 fps.

## Verification

- Embedded script passed `node --check` syntax validation.
- Headless smoke run (Node stubs) simulated 4,200 frames — menu
  attract mode plus 60 seconds of gameplay with steering/climbing —
  with no runtime errors; ring detection, timer and distance behaved
  as expected.
- Real gameplay screenshots captured from the running game
  (`screenshots/1-play.jpg`, `2-ring.jpg`, `3-menu.jpg`) showing the
  chase view, terrain, target rings and lit HUD instruments.
- Official starter kit installed and `node main.ts` validation run:
  dossier generated successfully from `game/` and `screenshots/`.

## Repository assembly

- `game/index.html` — the game.
- `README.md`, `LICENSE` (MIT) — docs and license.
- `main.ts`, `serve.ts`, `shots.json` — official starter kit files
  (https://make.fun/c/best-flight-game-20261219-1200/kit).
- `vendor/makefun-game.ts` — kit library, copied verbatim.
- `screenshots/` — three real screenshots from the running game.
- `transcripts/build-log.md` — this file.
