# THE UNSEEN

> **You are not alone. Something is watching.**

A single-file, browser-based first-person survival horror game built from scratch using **HTML5**, **CSS3**, **JavaScript**, and **WebGL**—with zero external dependencies and no backend server required.

Explore a dark, claustrophobic facility, scavenge supplies, manage flashlight battery and stamina, and survive an entity hunting you in the dark.

### Objective
1. **Find all 3 fuses** scattered through the facility.
2. **Activate the generator** to trigger the lockdown override.
3. **Survive the lockdown** until the exit unlocks and **reach the exit**.

---

## Features

- **First-Person 3D WebGL Engine:** Custom vertex and fragment shaders with dual-cone flashlight illumination, muzzle flash lighting, surface grime/grid detail, and distance fog.
- **Atmospheric Lighting & Tension:** Flickering ceiling lights, dynamic vignette/dread response, screen shake, and jumpscare sequences.
- **Enemy AI & Mind Games:** Multi-state entity pursuit (stalking, investigating noise, chasing, and searching) with door-opening behavior, pathfinding, and audio cues.
- **Combat & Resource Management:** 3D pistol viewmodel with recoil and sway, limited ammunition with ammo pickups, flashlight battery management, and stamina-based sprinting/crouching.
- **Cross-Platform Controls:** Built for both desktop keyboards/mice and mobile touchscreens with responsive HUD scaling.
- **Persistent Settings:** Difficulty (`Stalker` / `Nightmare`), sensitivity, FOV, Y-axis inversion, graphics quality, and audio volume are saved locally via `localStorage`.

---

## Controls

### Desktop

| Key / Input | Action |
| :--- | :--- |
| `W` / `A` / `S` / `D` (or Arrow keys) | Move |
| `Mouse` | Look around (Pointer Lock) |
| `Shift` | Sprint |
| `C` / `Ctrl` | Crouch |
| `F` | Toggle flashlight |
| `E` | Interact (doors, items, generator) |
| `Space` / `Left Click` | Shoot |
| `P` / `Esc` | Pause game |

### Mobile

- **Left Joystick:** Move
- **Right Screen Area:** Drag to look around
- **Action Buttons:** Sprint, Crouch, Flashlight, Shoot, and Use/Interact
- **Top-Right Button (`II`):** Pause game

---

## Tech Stack

- **HTML5** & **CSS3** (responsive viewport and touch-friendly HUD)
- **JavaScript (ES6+)** & **WebGL** (custom 3D rendering, pathfinding, and procedural Web Audio sound synthesis)
- **LocalStorage** (client-side settings persistence)

No backend server or build step is required.

---

## Compatibility

Designed for modern desktop and mobile browsers supporting WebGL and Web Audio:

- **Desktop:** Chrome, Edge, Firefox, Opera
- **Mobile / Touch:** Android browsers and mobile touchscreens

*Note: Frame rates and visual performance depend on device GPU capabilities and browser graphics settings.*

---

## Play & Installation

- **Play Live:** [https://justincheriyantiju-glitch.github.io/the-unseen/](https://justincheriyantiju-glitch.github.io/the-unseen/)

### Run Locally

1. Clone or download the repository:
   ```bash
   git clone [https://github.com/justincheriyantiju-glitch/the-unseen.git](https://github.com/justincheriyantiju-glitch/the-unseen.git)
