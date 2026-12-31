# Neon Dasher

A fast-paced, single-file browser game built with vanilla JavaScript and HTML5 Canvas. No build step, no dependencies, no assets — open it and play.

![Neon Dasher gameplay](assets/neon-dasher.png)

## 🎮 Play

[Live Demo](https://enricjake.github.io/Neon-Dasher/)

## 🚀 Quick Start

1. Clone the repo
2. Open `index.html` in your browser (or serve it: `python3 -m http.server`)
3. Play!

## 📁 Project Structure

```
Neon-Dasher/
├── index.html    # Entire game (HTML + CSS + vanilla JS canvas)
├── assets/       # Screenshot used above
└── README.md     # This file
```

**Note:** Edit only `index.html` — the entire game lives in this single file.

## 🎯 How to Play

- **Goal:** Dodge the red shapes scrolling in from the right. One hit ends the run.
- **Gold orbs** are worth bonus points and refresh your combo timer — risky detours pay off.
- **Combo:** every dodge and orb extends your combo. Bonus points scale with it (capped), and near-misses pay extra.
- **Difficulty:** speed ramps continuously and jumps at score tiers — TURBO → OVERDRIVE → HYPERSPEED → LUDICROUS → IMPOSSIBLE — with faster spawns, bigger shapes, and shifting hues.
- **Best score** is saved between visits. Passing it mid-run triggers a NEW BEST celebration.

### Controls

| Input | Action |
|---|---|
| Drag (mouse or touch) | Move |
| Tap / click | Hop up |
| `Space` / `W` / `↑` | Hop up (hold `↑`/`↓` to glide) |
| `S` / `↓` | Hop down |
| `P` / `Esc` | Pause / resume |
| `M` or the SOUND button | Mute / unmute |
| `Space` on menu / game-over | Start / retry |

Pausing is automatic when the tab loses focus. Sound is synthesized live with WebAudio — no audio files.

## 🛠️ Development

### Local Testing

Open `index.html` directly in a browser, or serve the folder with any static server. There are no tests to run — verify by playing.

### Deployment

The site is hosted on GitHub Pages from the `main` branch. Any push to `main` auto-deploys (legacy Pages build type).

**Important:** The file MUST stay named `index.html` at repo root — Pages serves that path as the site root.

## 🏗️ Game Architecture

- **Rendering:** HTML5 Canvas, device-pixel-ratio aware (capped at 2×), always-on `requestAnimationFrame` loop
- **Delta time:** every speed, timer, and spawn interval is per-second and clamped, so gameplay is identical at 60 Hz and 144 Hz
- **States:** `menu` (attract mode) → `playing` ⇄ `paused` → `dead` (explosion, then stats)
- **Player:** fixed column at left; vertical movement only, exponential smoothing toward the target Y
- **Fair spawning:** obstacles spawn by distance travelled, clamped inside the screen, and kept clear of each other near the spawn edge so a survivable gap always exists
- **Collision:** forgiving circular hitboxes (slightly inside the drawn shapes) with a swept pass check, so high speed can't tunnel through a dodge
- **Performance:** cached glow sprites instead of per-shape `shadowBlur`; HUD DOM writes only when a displayed value changes
- **Accessibility:** `prefers-reduced-motion` disables shake/flash and snaps movement; screen-reader announcements for starts, tiers, and game over; visible focus rings

## 📝 License

MIT
