# ALTER EGO — Playtest Build (`v0.6.3`)

Mobile-first evolving Day/Night RPG platformer (playable sequentially from **Era 0 through Era 5**).

## Included Eras
- **Era 0 (`T1–T3`):** Prehistoric / Cave Age — pure text adventure (`flint`)
- **Era 1 (`T1–T8`):** Tribal / Early Village — graphical UI (`Shells`)
- **Era 2 (`T1–T8`):** Copper Age — hand-drawn notebook paper (`copper`)
- **Era 3 (`T1–T8`):** Ancient — 8-bit side-scroller (`coins`)
- **Era 4 (`T1–T8`):** Medieval — 16-bit vertical keep (`gold`)
- **Era 5 (`T1–T8`):** Early Industrial / Clockwork — Flash vector RPG + roguelike (`pence`, standalone `era5.html` `v0.5.4`)

## Playtest Notes
- Single-DOM sequential progression (`E0` → `E1` → `E2` → `E3` → `E4` → `E5`) with automatic `window`, `document`, `visualViewport`, RAF, and timer teardown between stages.
- Shared host `AudioContext` and persistent mute preference carry across `E1`–`E5`.
- Progress persists across reloads via `localStorage` (`alter_ego_full_v063_stage`).
- Use the **`DEV TOOLS:`** strip inside any stage (`+999`, `Skip Tier`, `Reset`) to test quickly; `Reset` clears all saved data and restarts at Era 0 (`T1`).
