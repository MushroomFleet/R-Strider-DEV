# R-Strider-DEV

Design documentation and development reference for TRON-STRIDER, a browser-based 3D mech combat game built with React Three Fiber. Features TRON-inspired wireframe aesthetics, split-control gameplay where the player pilots the legs while an AI turret handles targeting, and probability-based bullet-hell combat.

## Features

- **Split-Control Mech Combat** -- player controls movement and locomotion while an AI turret autonomously engages enemies
- **TRON Wireframe Aesthetic** -- neon-lit wireframe geometry with SVGA vertex shading, no PNG textures
- **Safety Toggle Mechanic** -- engage or disengage the AI turret with ammo conservation strategy
- **Level Editor** -- build and share custom geometric arenas
- **Complete Game Loop** -- main menu, hangar, combat, results screens with progression
- **React Three Fiber** -- runs in the browser with no install required

## Game Architecture

The game includes six main screens: Main Menu, The Hangar (loadout), Combat, Results, Level Editor, and Settings. The shared component layer provides 3D elements (Mech, Arena, Enemies), UI components (HUD, Ammo Bar), and game systems (state management, input handling, audio).

## Documentation

- `TRON-STRIDER-TINS-README.md` -- technical implementation specification covering architecture, screen flow, controls, combat mechanics, and enemy types
- `TRON-STRIDER-README_KJ.md` -- narrative design enhancement analysis with mythological framework mapping

## Controls

| Input          | Action                    |
|----------------|---------------------------|
| W/A/S/D        | Move / strafe             |
| Mouse           | Aim / look                |
| Left Click      | Toggle safety (AI turret) |
| Space           | Jump / dodge              |

## Tech Stack

- React + TypeScript
- React Three Fiber / Three.js
- Zustand (state management)
- Browser-based (no install)

## Support This Project

If this project interests you, please consider starring the repository.

[![Star on GitHub](https://img.shields.io/github/stars/MushroomFleet/R-Strider-DEV?style=social)](https://github.com/MushroomFleet/R-Strider-DEV)
