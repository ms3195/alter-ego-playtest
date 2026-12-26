# ALTER EGO — Playtest Build (`v0.6.4`)

Mobile-first evolving Day/Night RPG platformer (playable sequentially from **Era 0 through Era 5**).

## Included Eras
- **Era 0 (`T1–T3`):** Prehistoric / Cave Age — pure text adventure (`flint`)
- **Era 1 (`T1–T8`):** Tribal / Early Village — graphical UI (`Shells`)
- **Era 2 (`T1–T8`):** Copper Age — hand-drawn notebook paper (`copper`)
- **Era 3 (`T1–T8`):** Ancient — 8-bit side-scroller (`coins`)
- **Era 4 (`T1–T8`):** Medieval — 16-bit vertical keep (`gold`)
- **Era 5 (`T1–T8`):** Early Industrial / Clockwork — Flash vector RPG + roguelike (`pence`, standalone `era5.html` `v0.5.5`)

## Playtest Notes
- Single-DOM sequential progression (`E0` → `E1` → `E2` → `E3` → `E4` → `E5`) with automatic `window`, `document`, `visualViewport`, RAF, and timer teardown between stages.
- Shared host `AudioContext` and persistent mute preference carry across `E1`–`E5`.
- Progress persists across reloads via `localStorage` (`alter_ego_full_v064_stage`).
- Use the **`DEV TOOLS:`** strip inside any stage (`+999`, `Skip Tier`, `Reset`) to test quickly; `Reset` clears all saved data and restarts at Era 0 (`T1`).

## Unified Playtest Build (`unified.html` — `v0.8.1`)
- Era-less **43-tier** continuous single-DOM build (`T1`–`T43`) porting the full standalone renderers, physics, combat, curved roundabout town, 4 Night room templates, `WEAPONS`/`ARMOR`/`MARKET`/`TAVERN`/`LIBRARY`/`ARENA`, `STR`/`INT` stat-gated jobs, directional cone charge, clean era-free `[DEV]` logs, gradual sketch-to-8-bit morph (`e2 T6–T8` → `e3 T1–T3`), and zero-AA 16-bit → Flash pipeline into one persistent dark outer shell (`#12151e`–`#17141a`, warm parchment `<canvas>` inside the dark frame during the sketch stage).
- Progress persists via `localStorage` (`alter_ego_unified_v080_stage`, preserved for seamless tester upgrades); `index.html` remains on `v0.6.4` for comparison.

