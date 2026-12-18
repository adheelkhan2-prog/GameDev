# Chrono Shift

A 2D time-manipulation platformer that runs in the browser, built with Phaser 4, React, Vite and TypeScript.

**▶ [Play it now](https://adheelkhan2-prog.github.io/GameDev/)** (desktop with a keyboard recommended)

## How to play

| Key | Action |
|---|---|
| A / D or ← / → | Move |
| Space, W or ↑ | Jump (press again in the air for a double jump once unlocked) |
| E | Time Slow: enemies and hazards slow down for a few seconds, then it recharges |
| Q | Dash (unlocked after Level 2) |
| F | Shoot (unlocked after Level 3) |
| Esc | Pause menu: Resume, Restart or Main Menu |

Collect every time crystal in the level, avoid spikes and enemies, then reach the exit to finish the level.

## Features

- **5 levels + boss chamber**: Levels 1–3 introduce drones, phase shifters and pulsars; Level 4 (Ruins) adds
  chasers and collapsing platforms; Level 5 (Future) is a denser neon level; the finale is a 3-phase boss fight.
- **Unlockable abilities**: double jump (after Level 1), dash (after Level 2) and shooting (after Level 3).
- **Ghost replay**: your previous run on a level is replayed as a translucent ghost to race against.
- **Score that carries through the run**, time bonuses, and a local high-score leaderboard.
- **Easy / Normal / Hard** difficulty, level select, volume and sound settings.
- **No asset files**: every texture is drawn in code (`BootScene`) and every sound is synthesised with the Web Audio API.

## Run locally

```bash
pnpm install
pnpm --filter @workspace/chrono-shift run dev   # dev server on port 5173
pnpm run typecheck                              # typecheck all packages
```

Every push to `main` builds the game and publishes it to GitHub Pages (`.github/workflows/deploy-pages.yml`).

## Project structure

```
artifacts/chrono-shift/src/game/
  scenes/        Boot, Cutscene, Menu, Level 1-5, Boss, Level Complete, Game Over, Victory
  objects/       Player, Collectible, Projectile, enemies/
  managers/      TimeManager, UIManager, SoundManager, GhostReplayManager
  utils/         settings, leaderboard
  constants.ts   tuning values and difficulty settings
  config.ts      Phaser game config and scene list
```

## How it's built

- **Shared `GameScene` base class**: every level extends it and only defines its own platforms, enemies,
  collectibles and spikes. The base class handles the player, camera, HUD, pause menu, scoring and ghost replay.
- **`BossScene`** extends `GameScene` and goes straight to the Victory screen when the boss is defeated.
- **Difficulty** is saved in `localStorage` and scales enemy speed and player health when a level starts.
