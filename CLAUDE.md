# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A collection of four standalone HTML5 canvas games for educational use, focused on digital wellness, anti-bullying, and environmental themes. Created by Immaginazione e Lavoro. UI text is in Italian.

## Running the Games

No build step, no server, no dependencies. Open `index.html` in a browser to access the homepage, or open any game file directly.

| Game | File | Controls |
|------|------|----------|
| Homepage | `index.html` | — |
| Escape The Screen | `escape-the-screen.html` | SPACE/Arrow to fly, SPACE to start/restart |
| Offline Rebellion | `offline-rebellion.html` | WASD to move, SPACE to attack, ENTER to start |
| Schiva i Bulli | `schiva-i-bulli.html` | WASD to move, SPACE to attack, F5 to retry |
| MR. GEB | `mr_geb_game.html` | A/D to move boat, W/S advance/retreat, hook collects plastic |

## Architecture

Each game is a **single self-contained HTML file** with all CSS and JavaScript inline. No external dependencies, no modules, no build tools.

### Common pattern across all three games

- **Canvas 2D API** (600×400px canvas) — no WebGL, no frameworks
- **Game loop** via `requestAnimationFrame` with separate `update()` and `draw()` calls
- **Input** via `keydown`/`keyup` event listeners; touch support in Escape The Screen only
- **State machine** using global variables (`gameState`, `lives`, `score`, etc.)
- **Collision detection** via AABB rectangle overlap or distance checks
- **Particle system** for visual feedback on hits and pickups
- **LocalStorage** used only in Escape The Screen (key: `ets_hs`) for high score persistence

### Per-game specifics

**Escape The Screen** — Flappy Bird-style vertical scroller. Player dodges social media notification enemies. Has three power-ups (Calm Boost, Grass Shield, Airplane Mode) and 5 lives.

**Offline Rebellion** — Top-down movement through a scrolling forest. Dodge/attack 7 aliens with zigzag AI. Win by reaching the right-edge META line within 3 minutes.

**Schiva i Bulli** — Top-down school corridor. Bullies spawn and chase the player, shooting Italian/English insult "bullets". Difficulty escalates every 15 seconds.

**MR. GEB** — Top-down ocean scene (680×480). Player steers a boat to collect floating plastic with a hook (+1 pt each) while dodging debris falling from the sky. 4 lives; speed increases every 20s.

### index.html — homepage

Also a single self-contained file. Differs from the games in two ways: it imports **Press Start 2P** from Google Fonts (the only external dependency in the project), and it runs three independent `requestAnimationFrame` loops — one for the hero platform scene and one animated canvas preview per game card.

### Visual style conventions

- Retro pixel-art aesthetic: monospace font (Courier New), dark backgrounds, glow effects
- No anti-aliasing; intentional low-poly look
- Vignette overlay on canvas edges
- All drawing is done procedurally via Canvas API (no image assets)
