# 🏍️ Riftbrawl v3

https://github.com/smuk-source/riftbrawl/blob/main/Screenshot_20261228-224329.png

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![WebGL 2.0](https://img.shields.io/badge/WebGL-2.0-orange.svg)](https://khronos.org/webgl/)
[![Mobile Friendly](https://img.shields.io/badge/Mobile-Responsive-brightgreen.svg)]()

> A futuristic, high-octane anti-gravity combat racing game built from scratch using pure WebGL 2.0, HTML5, and vanilla JavaScript. Ride hover bikes through psychedelic rifts, brawl with rivals, fire missiles, morph your craft, and survive black holes!

---

## 🚀 Features

- **Anti-Gravity Combat Racing**: High-speed racing coupled with brutal motorcycle-brawler mechanics.
- **7 Rivals & Diverse Arsenal**: Punch, kick, throw weapons, shoot lasers, launch missiles, drop traps, and overcharge with Surge.
- **Adaptive Craft Morphing**: Instantly transform your craft mid-race between:
  - 🏍️ **Hover Bike**: Maximum turn agility & handling.
  - ✈️ **Jet**: Ultimate boost duration & top speed.
  - 🤖 **Titan Robot**: Heavy armor, massive melee damage, and wall-smashing strength.
- **11 Unique Events**: Race through neon cyber cities, acid cathedrals, asteroid belts, underwater trenches, and wormhole dimensions.
- **Dimensional Rifts & Hazards**: Portals to alternate realities (Time, Dimension, Quantum), gravity-bending black holes, roaming drones, and giant rift wyrms.
- **Garage & Upgrade System**: Earn credits to upgrade Engine, Armor, and Strike damage, plus unlock frames and neon cosmetics.
- **Full Control Options**: Support for Keyboard, Touch/Drag virtual joystick, and Mobile Device Tilt (Gyroscope).
- **Pure WebGL 2.0 Engine**: Custom procedural track generation, volumetric lights, lighting trails, bloom, and audio synthesis—all with zero bulky external dependencies.

---

## 🕹️ Controls

### ⌨️ Keyboard
| Action | Key |
| :--- | :--- |
| **Steer** | `←` / `→` (or `A` / `D`) |
| **Brake** | `↓` (or `S`) |
| **Jump** | `↑` (or `W`) |
| **Boost** | `Spacebar` |
| **Dash (Left / Right)** | `Q` / `E` *(Invincible during dash)* |
| **Melee Strike** | `J` (or `Z`) |
| **Melee Kick** | `K` (or `X`) |
| **Fire Lasers** | `L` (or `F`) *(Hold to fire)* |
| **Special Weapon** | `M` *(Missiles, cluster bombs, etc.)* |
| **Morph Craft** | `T` *(Bike ⇄ Jet ⇄ Titan)* |
| **Surge Overcharge** | `U` *(When full)* |
| **Pause** | `Esc` / `P` |

### 📱 Mobile Touch & Tilt
- **Steer**: Drag your thumb on the left half of the screen, or enable **Tilt** in settings.
- **Jump**: Flick upward on the steering area.
- **Dash**: Flick quickly left or right.
- **Action Buttons**: Right-side buttons for **Hit**, **Kick**, **Boost**, **Fire**, **Special**, **Jet/Morph**, and **Surge**.

---

## 🛠️ Development & Local Setup

The game is entirely self-contained within a single HTML file with inline assets, making it exceptionally lightweight and instant to run.

### Prerequisites
You need a local web server to serve the assets and handle WebGL contexts correctly.

### Running Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/smuk-source/riftbrawl-v3.git](https://github.com/smuk-source/riftbrawl-v3.git)
   cd riftbrawl-v3
