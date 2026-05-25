# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Project Overview

**Sunset Shooter** is a self-contained, retro 2D side-scrolling shooter game built with vanilla HTML, CSS, and JavaScript. The entire game lives in a single `index.html` file with no external dependencies, build step, or server required.

The game features:
- Player ship with movement (WASD/arrows) and shooting (spacebar)
- Two enemy types: Drifter (straight movement) and Weaver (sine-wave pattern)
- Wave-based difficulty progression
- Score tracking and high-score persistence via localStorage
- Particle effects and collision detection
- Dreamy sunset color palette rendered with Canvas gradients

---

## How to Run

1. Open `index.html` in any web browser
2. The game starts on the start screen
3. Press SPACE to begin playing

No build step, no server, no dependencies — it just works.

---

## Git Workflow

**Always push to GitHub as we develop.** After each meaningful change:

1. Test the change in the browser to ensure it works
2. Commit with a clear message: `git commit -m "Clear description of what changed"`
3. Push to GitHub: `git push`

### Commit Message Format

Use imperative style, one line, focused on what changed:

- ✅ `Add enemy bullet system` (what you added)
- ✅ `Fix collision detection for weaver enemies` (what you fixed)
- ✅ `Increase wave 1 spawn rate` (what you changed)
- ✅ `Add sound effects for shooting` (what you added)

If more detail is needed, add it in the commit body:
```
git commit -m "Add enemy bullet system

- Enemies fire projectiles starting at wave 3
- Enemy bullets move left at 300 px/s
- Collision detection with player implemented
- Player invincibility frame applies to both bullets and enemies"
```

**Why:** Clean history means we can easily see what was done when, revert changes if needed, and never lose work. Each commit is a checkpoint.

---

## File Structure

```
Sunset Shooter/
├── index.html        ← The entire game (single file, ~420 lines)
├── .gitignore        ← Git configuration
└── CLAUDE.md         ← This file
```

All game logic, styles, and Canvas rendering are inline in `index.html`.

---

## Architecture & Key Patterns

### Game Loop
The game uses `requestAnimationFrame` with **delta-time movement**:
```js
function gameLoop(timestamp) {
  update(timestamp);   // move everything, check collisions
  draw();              // render everything
  requestAnimationFrame(gameLoop);
}
```

Delta-time (`delta = (timestamp - lastTime) / 1000`) ensures movement is tied to real time, not frame rate. All movement multiplies by `delta`: `player.x += player.speed * delta`.

### Game States
Three states controlled by `gameState` variable:
- `'START'` — Start screen with instructions and high score
- `'PLAYING'` — Active gameplay
- `'GAME_OVER'` — Game over screen with final/best scores

Each state branches in the `draw()` function and has its own input handling.

### Player System
- `player` object: position, size, speed, lives, invincibility timer, shoot cooldown
- Movement: `keys{}` object tracks which keys are held (not a single keydown event)
- Shooting: Spacebar fires bullets with a 250ms cooldown to prevent spam
- Collision: 2-second invincibility after being hit (flicker effect)

### Enemy System
- `enemies[]` array stores all active enemies
- Two types: `'drifter'` (straight left) and `'weaver'` (sine-wave left)
- Spawning: Timer-based, interval decreases each wave
- Wave progression: Every 10 kills, wave increments and enemies speed up

### Collision Detection
Uses **AABB (Axis-Aligned Bounding Box)**:
```js
function rectsOverlap(a, b) {
  return a.x < b.x + b.width && a.x + a.width > b.x &&
         a.y < b.y + b.height && a.y + a.height > b.y;
}
```

Three collision types:
1. Player bullets vs enemies → remove both, add score, spawn particles
2. Enemies vs player → lose life, invincibility frame, game over if lives ≤ 0
3. Enemy bullets vs player (future feature) → same as above

### Visual Rendering
- **Background**: Linear gradient (indigo → violet → orange → gold)
- **Horizon glow**: Radial gradient centered on right edge (sunset effect)
- **Parallax stars**: Two layers (near/far) scrolling at different speeds
- **Sprites**: All drawn with `ctx.fillRect()` — no image files needed
- **Effects**: Glow via `ctx.shadowColor/shadowBlur`, particles fade via alpha

---

## Making Changes

### To modify game mechanics:
1. Edit the relevant section in `index.html` (search for function names)
2. Open the file in a browser to test immediately
3. No build step — changes are live on refresh

### Common edits:
- **Player speed**: Change `player.speed` value (default: 220)
- **Enemy difficulty**: Adjust `speed` in `spawnEnemy()`, or wave progression logic
- **Bullet speed/cooldown**: Edit `bullets` array creation and `player.shootCooldown`
- **Colors**: Find hex values in `drawBackground()`, `drawPlayer()`, `drawEnemies()`, etc.
- **Wave progression**: Change `if (enemiesKilled % 10 === 0)` threshold

### To test changes:
1. Save `index.html`
2. Refresh the browser (Cmd+R or Ctrl+R)
3. Play through the golden path: start → move → shoot → kill enemy → survive hit → game over → restart

---

## Key Code Sections

| Section | Lines | Purpose |
|---|---|---|
| Canvas setup + state | 30–50 | Initialize canvas, game state, timing |
| Input handling | 55–70 | `keys{}` object and event listeners |
| Player update/draw | 180–250 | Movement, shooting, collision prep |
| Enemy spawn/update | 270–330 | Wave system, enemy movement patterns |
| Collision detection | 360–390 | AABB checks for all three collision types |
| Background/stars | 95–150 | Gradient, glow, parallax rendering |
| HUD/screens | 150–180 | Score, lives, start/game-over screens |

---

## Testing Checklist

After any change, verify:
1. ✅ Start screen appears with sunset gradient and stars
2. ✅ SPACE starts the game
3. ✅ WASD/arrows move the ship smoothly and stay in bounds
4. ✅ Holding SPACE fires bullets with visible cooldown
5. ✅ Enemies spawn within 3 seconds and move left
6. ✅ Shooting an enemy: it disappears, score increases, particles burst
7. ✅ Enemy touching player: flickers, loses one life
8. ✅ Three lives lost: game over screen appears with scores
9. ✅ SPACE on game over: cleanly resets and restarts
10. ✅ High score persists: refresh the page, old high score still shows

---

## Future Feature Ideas

- Enemy bullets (add `enemyBullets[]` array, spawn from enemies wave 3+)
- Sound effects (add `<audio>` tags or Web Audio API)
- Difficulty select on start screen
- Boss enemies (larger, more health, special patterns)
- Power-ups (spread shot, shield, rapid fire)
- Leaderboard (localStorage array of top 10 scores)
- Mobile touch controls (map touches to movement/shoot)
- Pause functionality (add `'PAUSED'` state)

---

## Development Notes

- **Single-file design**: Keeps the game simple and shareable — just open the HTML file, no setup needed
- **No external dependencies**: Canvas API, vanilla JS, localStorage only
- **Delta-time is critical**: Ensures consistent speed across all machines and frame rates
- **AABB collision**: Fast and sufficient for retro-style gameplay; pixel-perfect not needed
- **localStorage for high score**: Persists across page refreshes within the same browser
- **Pixel art via rects**: Simple shapes with solid colors match the retro aesthetic; no sprites needed

---

## Repository

**GitHub**: https://github.com/billbowas/Sunset-Shooter-Practice

All work is tracked here. Push changes regularly with clean commit messages so we maintain a clear history of what was built and when.
