# Skythread — Ring Runner

An original, complete flight game in a single HTML file. No network requests,
no external assets — open `game/index.html` in a desktop browser and fly.

## How to play

You are in chase view behind a small prop plane over a green valley —
mountains, a winding river, pine forest, clouds, birds, and a lit runway
crossing the valley every few kilometres. Glowing rings float ahead:
thread them to score. Gold rings pay triple. Every ring adds time;
dead-centre hits score **PERFECT**. You start with 90 seconds.

- **Mouse** or **WASD / Arrow keys** — steer (bank, climb, dive)
- **Shift** (or hold mouse button) — boost
- **Space** — brake
- **P / Esc** — pause · **M** — mute · **R** — restart
- **Enter / Click** — start

Watch the instruments: compass tape with heading (top), altitude tape in
feet (left), airspeed tape in knots (right), artificial horizon (bottom),
plus score, combo, timer, level and hull integrity. Scraping the ground or
hitting a bird damages the hull; at zero, you crash. Rings get tighter and
faster as your level rises every 6 rings.

## Tech

- Canvas 2D with a small perspective projector for terrain, trees, clouds,
  rings, birds and runway — all procedural, seeded so the valley is stable.
- All sound synthesized live with WebAudio (engine, wind, ring chimes);
  no audio files.
- Fixed-clamp delta time, particle effects, screen shake, attract mode
  behind the menu. Runs offline from its own file at 60 fps.

## License

MIT

## Competition

Entry for [Make the best flight game](https://make.fun/bounty/best-flight-game-20261219-1200) on make.fun.

![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)
![rank](https://make.fun/badge/best-flight-game-20261219-1200/a4087705/skythread-flight-game/rank.svg)
![reward](https://make.fun/badge/best-flight-game-20261219-1200/a4087705/skythread-flight-game/reward.svg)
