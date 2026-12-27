# 3D ASCII Christmas Tree

> A real-time 3D ASCII Christmas tree animation with spinning lights, popping gifts, falling snow, and dual-pass bloom on HTML5 Canvas.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Canvas 2D](https://img.shields.io/badge/Canvas_2D-1E293B?style=flat-square)

---

## Overview

A full-screen, looping 20-second 3D ASCII scene rendered entirely with monospace characters on a deep midnight backdrop. Every element—from snow-dusted pine foliage and spiral fairy lights to wrapped gifts and an extruded spinning star—is projected in 3D space, depth-sorted via a custom Z-buffer, and finished with soft additive bloom.

## Features

- **Custom 3D ASCII Engine** — Projects thousands of seeded 3D points through a perspective camera with continuous yaw/pitch rotation, a typed-array Z-buffer (`Float32Array`/`Uint8Array`), and a luminance character ramp (`.:-=+*o%#&@`).
- **Detailed Holiday Scene** — Builds pine foliage with snow tips, a grooved trunk, spiral garland lights, 110 color-cycling bulbs, 30 spherical ornaments, a double-sided extruded star topper, 6 patterned gift boxes (with ribbons, bows, and a stacked box), ground rings, and 420 drifting snowflakes.
- **Choreographed 20-Second Loop** — Swirls particles into place, ignites garland and bulb strands, pops ornaments in with bounce easing, drops gifts with popping lids and spark bursts, reveals the star with a shockwave ring and rotating rays, and concludes with a particle explosion.
- **Decoded ASCII Greeting** — Scrambles through glyph characters before locking into `MERRY CHRISTMAS` and `2026` below the tree.
- **Offscreen Bloom Compositing** — Paints crisp ASCII cells onto an offscreen canvas, then layers two blurred `lighter` passes, radial glows, a star-impact flash, and a radial vignette.
- **Responsive Character Grid** — Dynamically scales font size, grid columns/rows, and projection scale on viewport resize with DPR capping (`≤ 2`).

## Controls & Interactions

| Input / Control | Action |
| :--- | :--- |
| `Click` anywhere | Restarts the 20-second animation loop from the beginning |
| `Space` | Pauses or resumes the animation |
| `R` | Restarts the animation from the beginning |
| `?t=<seconds>` (URL query) | Loads the scene paused at the specified timestamp |

## Project Structure

```text
ascii-christmas-tree/
├── index.html   # Full-viewport canvas host and JetBrains Mono font import
├── style.css    # Reset, dark backdrop, full-bleed canvas, and cursor styling
├── script.js    # 3D projection, Z-buffer ASCII renderer, animations, and bloom
└── README.md    # Project documentation
```

## Getting Started

No build step or package installation required.

1. **Open directly**: Open `index.html` in any modern browser.
2. **Via the [Playground](../../README.md) dashboard** (from the repository root): Run `node server.js` (or `start-playground.bat` on Windows) and open `http://localhost:8000/#ascii-christmas-tree`.
3. **Standalone local server** (from this folder):
   ```bash
   python -m http.server 8000
   ```

## Tech Stack

- **HTML5** — Full-screen `<canvas id="scene">`, responsive viewport metadata, and Google Fonts (`JetBrains Mono`)
- **CSS3** — Full-viewport overflow-hidden layout, dark theme (`#05070f`), and monospace typography
- **JavaScript (ES6+)** — Canvas 2D API with offscreen bloom compositing, custom 3D perspective projection and Z-buffer rasterizer, deterministic PRNG, custom easing functions, `requestAnimationFrame`, and `URLSearchParams`
