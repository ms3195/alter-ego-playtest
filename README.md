# ALTER EGO — Playtest Build (`v0.9.1`)

Mobile-first evolving Day/Night RPG platformer built on a clean 5-layer single-DOM architecture (`DATA`, `SIM`, `RENDER`, `INPUT`, `AUDIO`).

## Active Playtest Build
- **[`fresh.html`](./fresh.html) (`v0.9.1`, `T1–T30`)** — Continuous 30-tier progression from stark monochrome cave text parser to crisp zero-AA 16-bit Mediterranean side-scroller with `coins` & `shards` (`◆`), four core stats (`STR` / `DEX` / `STA` / `INT`), Day/Night loop (`06:00 → 22:00`, KO `INJ` at `14:00`), physical buildings (`HOME`, `JOB`, `WEAPONS`, `ARMOR`, `MARKET`, `LIBRARY`, `ARENA`, `TAVERN`, `EVOLVE`), elevated ledges, smashable crates, 3-hit combo + `DASH` + `INT` bolt, parallax hills & aqueduct, East Exit Gate (`WAKE UP`), weather, and shielded enemies.

## Playtest Notes
- Progress persists via `localStorage` (`alter_ego_fresh_v090`, `schemaVersion: 1`).
- Use the **`DEV TOOLS: v0.9.1`** strip (`+999`, `Skip Tier`, `Reset`) to test quickly; `Reset` clears saved progress and restarts from the beginning.
- Android WebView safe viewport (`visualViewport.height || innerHeight`, natural `max-width: 480px` flow, zero `100vh`/`100dvh`/`clamp()`/`iframe`).
