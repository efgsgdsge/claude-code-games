# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository

GitHub: https://github.com/efgsgdsge/claude-code-games
All changes should be committed with clean messages and pushed to `origin master`.

## Project Structure

This is a collection of self-contained browser games — each game is a **single HTML file** with embedded CSS and JavaScript. No build step, no dependencies, no package manager.

| File | Game |
|------|------|
| `tictactoe.html` | Tic Tac Toe — 2-player and unbeatable AI (minimax) |
| `spaceduel.html` | Space Duel — canvas boss shooter, two-phase enemy |
| `battlezone.html` | BattleZone — top-down 2D PUBG-style shooter |

## Running Games

Open any HTML file directly in Brave (or any browser):
```
& "C:\Program Files\BraveSoftware\Brave-Browser\Application\brave.exe" "<file>.html"
```

## Architecture Patterns

**Audio:** All sound effects use the Web Audio API with procedurally generated tones — no external audio files. The `playSound(type)` function in each game handles this. Always resume `AudioContext` on a user gesture.

**Rendering:** Games use HTML5 Canvas with `requestAnimationFrame`. The game loop structure is `update()` → `draw()` called each frame.

**World vs Screen coordinates:** `battlezone.html` has a large world (`WORLD = 2000`) with a camera offset (`cam.x`, `cam.y`). All world-space drawing uses `ctx.translate(-cam.x, -cam.y)`. UI elements (minimap, HUD, crosshair) are drawn after `ctx.restore()` in screen space.

**Collision:** Obstacle collision uses AABB for rectangles and circle-circle for tree obstacles. The `collidesWithObstacles(x, y, r)` function is the single collision check used for both player and bullets.

**Git workflow:** Commit after each meaningful change. Push to GitHub so there's always a saved version.
