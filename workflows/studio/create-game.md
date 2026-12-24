---
description: Route, prototype, build, playtest, and publish 2D or 3D games across Godot, Unity, Unreal, Phaser, Three.js, PixiJS, Bevy, and Roblox.
---

# Workflow: Create Game

## Skills Activated

- `gamedev-router` — Automatically picks the right engine, genre, and discipline skills
- `game-loop` — Core playable-loop design & iterative playtest refinement
- `prototype-fast` / `game-jam` — Vertical-slice scoping for fast shipping
- `game-docs` — Lean GDD (`projects/games/<slug>/GDD.md`)
- `game-visuals`, `game-ui-ux`, `game-feel`, `audio-design`, `level-design` — Polish & juice
- Engine packs: `godot-*`, `unity-*`, `unreal-*`, `phaser-*`, `threejs-*`, `pixijs-rendering`, `bevy-ecs`, `roblox-*`, `pygame-core`, `love2d-core`, `defold-core`, `ebitengine-game`
- Genre packs: `platformer`, `roguelike`, `rpg`, `puzzle`, `fps-shooter`, `card-game`, `tower-defense`, `survival-crafting`, `visual-novel`
- Publishing: `web-game-playtest`, `itch-publish`, `steam-publish`

## Steps

1. **Route Engine & Genre (`gamedev-router`)**
   - Decide target platform (Web browser / Android / PC / Roblox) and engine (e.g., Phaser/Three.js for instant mobile/web play, Godot for 2D/3D cross-platform, Unity/Unreal for heavy 3D).
2. **Write Lean GDD (`game-docs`)**
   - Define core verb, win/loss condition, controls, progression loop, and visual style inside `projects/games/<slug>/GDD.md`.
3. **Build Vertical Slice (`prototype-fast`, `game-loop`)**
   - Get a playable loop running first (movement + primary action + objective + restart).
4. **Add Juice, UI & Audio (`game-feel`, `game-ui-ux`, `audio-design`)**
   - Screen shake, hit-stop, particles, responsive touch/keyboard input, HUD, SFX, and save state (`save-systems`).
5. **Playtest & Publish (`web-game-playtest`, `itch-publish`, `steam-publish`)**
   - Run automated/visual playtests, optimize frame pacing (`gamedev-performance-optimization`), and export builds.
