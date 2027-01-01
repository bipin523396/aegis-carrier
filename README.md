# AEGIS CARRIER — 3D Naval War

A single-file 3D naval warfare game built with **Three.js** (`r128`) featuring an aircraft carrier command campaign, mobile & laptop modes, escort fighters, submarines, depth charges, dynamic weather (day/dusk/night/storms), upgrades, and a Level 10 boss carrier.

## Play Online
- **Main Game (`AEGIS CARRIER`)**: [`index.html`](./index.html)
- **Previous Missile Defense Game (`AEGIS STORM`)**: [`missile-duel.html`](./missile-duel.html)

## Features
- **Device Selection (`MOBILE` / `LAPTOP`)**:
  - **Mobile**: Portrait touch layout clear of notches, bottom-left analog joystick, thumb weapon buttons (including **Depth Charge**), multi-touch, and lighter rendering settings for smooth FPS.
  - **Laptop**: Wide landscape view with full shadows, on-screen drive buttons (`▲ ◀ ▼ ▶`), **`WASD` / Arrow keys**, mouse aim & click fire, **`1`/`2`/`3`** weapon switch, **`Space`** shield, **`F`** launch jets, and **`P`** pause.
  - Switch anytime from the Pause menu (**Change device**).
- **Carrier (`CVN-78 AEGIS`)**: Detailed angled flight deck with markings, island tower, rotating radars, 4× CIWS auto-guns, 2× twin-barrel cannons, missile salvos, depth charges, energy shield, launchable stealth fighter squadrons, and **automatic protective escort fighters**.
- **10-Level Campaign**: 12+ enemy ships on screen with reinforcement waves, patrol boats, frigates, destroyers, cruisers, diving submarines firing wake-trailing torpedoes, enemy fighter jet groups, night ops (Level 4+), storms with rain/lightning (Level 7+), post-level upgrades, and the Level 10 Boss (`CV-00 LEVIATHAN`).
- **Audio & Effects**: Procedural Web Audio API sound effects, custom GLSL sky/ocean shaders, wakes, explosions, splashes, and sinking animations.
