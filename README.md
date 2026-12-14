# 2D Brick Breaker — OpenGL & Neon Cyber Arcade Edition

[![Play Live Demo](https://img.shields.io/badge/%E2%96%B6%20PLAY%20LIVE%20DEMO-NEON%20BREAKER-38BDF8?style=for-the-badge&logo=githubpages&logoColor=white)](https://islam37.github.io/2D-Brick-Breaker-OpenGL/)
[![C++ OpenGL](https://img.shields.io/badge/Desktop-C%2B%2B%20%7C%20OpenGL%20%7C%20FreeGLUT-A78BFA?style=for-the-badge&logo=cplusplus&logoColor=white)](#5-how-to-build-and-run-desktop-c--opengl)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Web%20%7C%20Mobile-34D399?style=for-the-badge)](https://islam37.github.io/2D-Brick-Breaker-OpenGL/)

> **Live Web & Mobile Game (GitHub Pages):**  
> **[https://islam37.github.io/2D-Brick-Breaker-OpenGL/](https://islam37.github.io/2D-Brick-Breaker-OpenGL/)**

---

## Academic Information

- **Course:** Computer Graphics & Image Processing Lab (`CSE 402`)
- **Department:** Computer Science and Engineering, Metropolitan University, Sylhet
- **Submitted To:** **Shrabanti Chowdhury**, Lecturer, Department of CSE
- **Submitted By:**
  - **Islam Uddin** (ID: `231-115-063`)
  - **Yousuf Bin Nazib** (ID: `231-115-064`)
  - **Batch:** 58 | **Section:** B

---

## 1. Project Overview

This repository contains **two complementary editions** of a 2D Brick Breaker arcade game:

1. **Desktop Native Edition (`src/` — C++, OpenGL, GLU, FreeGLUT):**  
   Built to demonstrate core 2D computer graphics algorithms and interactive real-time rendering for **CSE 402**, featuring Bresenham's circle algorithm, OpenGL primitives with alpha blending, 5-level multi-ball progression, armored multi-hit bricks, and aspect-ratio-preserving viewport reshaping.
2. **Web & Mobile Cyber Arcade Edition (`docs/index.html` — HTML5 Canvas, CSS3, Vanilla JS, Web Audio API):**  
   A zero-dependency browser & mobile arcade experience (**NEON BREAKER**) deployed on [GitHub Pages](https://islam37.github.io/2D-Brick-Breaker-OpenGL/), preserving the same core coordinate system, Circle-AABB physics, and Bresenham circle renderer while adding a responsive Neon Cyber UI, 5 brick types, 7 collectible power-ups, synthesized audio, themes, achievements, daily challenges, and a local leaderboard.

---

## 2. Key Features

### A. Core Computer Graphics & Desktop OpenGL Edition (`src/`)
- **OpenGL 2D Primitives & Blending:** Uses `GL_QUADS`, `GL_LINES`, `GL_LINE_LOOP`, `GL_LINE_STRIP`, and `GL_POINTS` with `GL_BLEND` (`GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA`) for gradient backgrounds, playfield corner brackets, 3D-beveled bricks, glowing paddle, and particle bursts.
- **Bresenham's Circle Drawing Algorithm ([`src/Bresenham.h`](src/Bresenham.h)):** Integer decision-parameter (`d = 3 - 2r`) circle rasterization using 8-way octant symmetry (`plotCirclePoints`, `drawBresenhamCircle`) to render balls, outer halos, 10-point fading motion trails, and HUD life indicators.
- **Sub-Stepped Physics & Viewport Scaling:** 60 FPS timer loop (`glutTimerFunc`) with 4 physics sub-steps per frame, Circle-vs-AABB collision detection, and letterboxed 4:3 reshaping (`gluOrtho2D` + `glViewport`).
- **5-Level Multi-Ball Progression:**
  - 5 distinct stages (*Classic*, *Twin Strike*, *Triple Threat*, *Citadel*, *Supernova*) with progressive ball speed and level-clear bonuses.
  - Multi-ball scaling across levels (**1 ball** on Level 1 → **2 balls** on Level 2 → **3 balls** on Levels 3–5) plus a **12× combo streak Extra Ball** reward.
  - **Armored Bricks (2–3 HP)** with metallic inner frames, HP indicator pips, hit-flash feedback, and crack lines when damaged.

### B. Neon Breaker Web & Mobile Arcade Edition ([Live Demo](https://islam37.github.io/2D-Brick-Breaker-OpenGL/))
- **Adaptive PC UI & Mobile UI:** Automatically detects desktop vs. touch/mobile devices (with manual `Auto / PC / Mobile` override in Settings). Mobile mode provides a dedicated **Touch Drag Pad** below the arena so your finger never blocks the paddle, plus holdable `◀ Left / Launch / Right ▶` controls.
- **5 Distinct Brick Types:**
  - **Normal:** 1-hit neon bricks (`10 pts`).
  - **Strong:** Multi-hit armored bricks (`2–3+ HP`) with HP pips, crack lines, and `20 pts` break reward.
  - **Bonus (`★`):** High-value golden bricks (`50 pts`).
  - **Explosive (`✹`):** Detonates a 3×3 neighborhood with an expanding shockwave ring and chain reactions.
  - **Special (`?`):** Guaranteed to drop a collectible power-up capsule.
- **7 Collectible Power-Ups (with live HUD timer pills):**
  - `W` **Wide Paddle** • `M` **Multi-Ball** (up to 5 simultaneous balls) • `L` **Laser Paddle** (auto-firing twin turrets) • `S` **Slow Ball** • `+1` **Extra Life** • `F` **Fireball** (pierces 1-HP bricks & deals double damage) • `G` **Magnetic Paddle** (catches & relaunches balls).
- **5 Sectors & 4 Difficulty Modes:** *Classic*, *Neon City*, *Space*, *Cyber Arena*, and *Final Challenge* across **Easy**, **Normal**, **Hard**, and **Expert** difficulties.
- **Procedural Web Audio Synthesizer:** Zero-dependency sound effects (paddle, wall, combo-pitched brick hits, explosions, power-ups, extra life, level clear, game over) and an ambient synthwave background loop with independent Music & SFX volume sliders.
- **Player Hub (`🏆`), Themes & Persistence:**
  - Editable **Player Profile** (name + 6 arcade avatars).
  - **Local Top-10 Leaderboard**, **Statistics Dashboard**, **6 Unlockable Achievements** with animated toast alerts, and a date-seeded **Daily Challenge**.
  - **4 Visual Themes:** *Neon Cyber*, *Classic Arcade*, *Space Galaxy*, and *Minimal Dark*, all persisted safely in `localStorage`.

---

## 3. Controls

| Input | Desktop OpenGL (`BrickBreaker.exe`) | Web & Mobile ([Live Demo](https://islam37.github.io/2D-Brick-Breaker-OpenGL/)) |
| :--- | :--- | :--- |
| **Left / Right Arrow** or **A / D** | Move paddle left / right | Move paddle left / right |
| **Mouse Drag / Touch Pad Slide** | Drag inside playfield to steer paddle | Drag on arena or dedicated mobile Touch Pad |
| **Space** or **Click / Tap / Launch** | Launch ball(s) / Advance cleared level | Launch ball(s) / Release magnet ball / Next level |
| **P** (or **Esc** on Web) | Pause / Resume gameplay | Open / Close Pause menu (or close modals) |
| **R** | Restart game from Level 1 | Restart game from Level 1 |
| **M** | — | Mute / Unmute audio |
| **Fullscreen (`⛶`)** | Resizable aspect-locked window | Toggle browser Fullscreen mode |
| **Esc** (Desktop OpenGL) | Exit desktop application | — |

---

## 4. Project Structure & Viva Responsibilities

```text
2D-Brick-Breaker-OpenGL/
├── src/
│   ├── main.cpp        # OpenGL entry point, init, display, reshape & 60 FPS timer loop
│   ├── Config.h        # Window, arena, paddle, multi-ball, level & color constants
│   ├── Bresenham.h     # Reusable Bresenham circle-drawing algorithm (8-way symmetry)
│   ├── GameState.h     # Structs (Brick, Ball, Particle, ScorePopup, TrailPoint) & state
│   ├── Renderer.h      # [Islam Uddin] Scene rendering, armored bricks, trails, HUD & banners
│   ├── Input.h         # [Islam Uddin] Keyboard, mouse/touch-drag & viewport coordinate mapping
│   └── Physics.h       # [Yousuf Bin Nazib] Multi-ball motion, level layouts, collisions & scoring
├── docs/
│   └── index.html      # Self-contained Web & Mobile Neon Cyber Arcade edition (GitHub Pages)
├── build.bat           # Windows batch script to compile bin\BrickBreaker.exe
├── run.bat             # Builds (if needed) and launches bin\BrickBreaker.exe
├── Makefile            # Make build configuration
└── README.md           # Project documentation, controls, architecture & live link
```

---

## 5. How to Build and Run (Desktop C++ / OpenGL)

**Prerequisites:** Windows with MinGW (`g++`) and FreeGLUT installed.

### Option A: Using Batch Scripts (Recommended)
1. **Compile the executable:**
   ```bat
   .\build.bat
   ```
2. **Launch the game:**
   ```bat
   .\run.bat
   ```

### Option B: Direct `g++` Command
```bat
if not exist bin mkdir bin
g++ src\main.cpp -DFREEGLUT_STATIC -lfreeglut_static -lopengl32 -lglu32 -lgdi32 -lwinmm -o bin\BrickBreaker.exe
bin\BrickBreaker.exe
```

---

## 6. Play Online (PC & Mobile Browser)

No installation required — open directly in Chrome, Edge, Firefox, or Safari (Desktop, Android, or iOS):

- **Live Game URL:** [https://islam37.github.io/2D-Brick-Breaker-OpenGL/](https://islam37.github.io/2D-Brick-Breaker-OpenGL/)
