# AGENTS.md

Single-file static game. No build step, no dependencies, no tests.

## Repo layout

- `index.html` — the entire game (HTML + CSS + vanilla JS canvas). Edit this file only.
- `assets/neon-dasher.png` — README gameplay screenshot (not loaded by the game).
- `.juno_task/`, `.team/`, `.devin/` — tool logs/metadata, not source. Do not edit or commit.

## Deploy

Live site is GitHub Pages, served from `main` branch root. Any push to `main` auto-deploys (legacy Pages build type).

- URL: https://enricjake.github.io/Neon-Dasher/
- Repo: https://github.com/enricjake/Neon-Dasher

The file MUST stay named `index.html` at repo root — Pages serves that path as the site root.

## Verification

Open `index.html` directly in a browser, or push to `main` and load the Pages URL. No commands to run. (Headless check used during the 2026-12-31 rework: Python Playwright driving Chromium — start, pause/resume, mute, resize, death → game-over → Space-restart, zero console errors.)

## Game architecture (non-obvious from the single file)

- Always-on `requestAnimationFrame` loop; state machine `menu | playing | paused | dead`. Menu is an attract mode (drifting starfield/grid, bobbing player) — the loop never stops, so there is no double-start risk; `startGame()` early-returns while playing.
- **All gameplay math is delta-time based** (px/sec, seconds, clamped dt ≤ 1/30). Do not reintroduce per-frame increments — that made 120 Hz screens play at double speed.
- Player is fixed at left (`x` = 14% of width, clamped 48–130); obstacles scroll left. Vertical movement only via one unified Pointer Events path (drag = absolute Y, tap = hop), plus keyboard hop/glide (`Space`/`W`/`↑` up, `S`/`↓` down). Held keys glide; tapped keys hop — both is intentional.
- Difficulty: `speed` ramps 300→1500 px/s plus a bump per score tier; obstacles spawn by **distance travelled** (not time), clamped on-screen and gap-checked near the spawn edge (`fairY`) so runs are always survivable. Orbs spawn on a timer.
- Collision hitboxes are forgiving circles (`size × 0.38`) inside the drawn shapes; dodges are detected with a swept column-crossing check.
- Canvas is DPR-aware (capped 2×) with the transform re-applied each frame; resize rescales/clamps everything, including mid-run.
- No `setTimeout` in game flow — tier banner and death→game-over timing are tracked against game `time` in the loop. Pause on `P`/`Esc`, tab-hide, and window blur.
- Sound is a tiny WebAudio synth (no assets); mute state persists in `localStorage` (`neon-dasher-muted`), best score in `neon-dasher-best`. All storage access is wrapped — it must never throw.
- DOM HUD writes are cached (`shown`) and only fire on value change; glow is pre-rendered sprites, not `shadowBlur`.
