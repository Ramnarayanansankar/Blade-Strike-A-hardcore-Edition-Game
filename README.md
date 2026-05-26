# 🗡️ Blade Strike: Hardcore Edition

**Blade Strike** is a high-octane, browser-based arcade game built with vanilla JavaScript and HTML5 Canvas. Precision is everything—hit the target, avoid the steel, and climb the global ranks.

## 🚀 Overview

In **Blade Strike**, your goal is simple but punishing: embed all your assigned knives into a rotating wooden target. If you hit an existing knife, you crash. If you clear the stage, the target shatters and you move to the next level. 

This version includes the **Hardcore Mode**, designed specifically to test the limits of your reaction time with erratic speeds and sudden directional shifts.

---

## ✨ Key Features

* **Responsive Engine:** Runs at a smooth 60 FPS using `requestAnimationFrame`.
* **Two Distinct Game Modes:**
    * **Classic:** A steady difficulty curve for the casual striker.
    * **Hardcore:** Extreme speed multipliers and jerky rotation patterns.
* **Procedural Level Generation:** Levels 1–4 are standard rounds, while every 5th stage is a **Boss Challenge** with increased knife counts.
* **Dynamic Particle System:** Custom wood splinters and metal sparks generated on every impact.
* **State-Guard Logic:** Robust collision handling that prevents "double-trigger" freezes during rapid fire.
* **Persistent Scoring:** High scores and stages are saved locally via `localStorage`.

---

## 🎮 How to Play

### Controls
* **Desktop:** Click anywhere on the screen (or press Space) to throw.
* **Mobile:** Tap anywhere on the screen to throw.

### Rules
1.  **Clear the Stack:** Throw all knives shown in the HUD (bottom-left) into the target.
2.  **Avoid the Steel:** If your knife hits another knife already stuck in the target, the game ends.
3.  **Combos:** Land hits in rapid succession to multiply your score.

---

## 🛠️ Technical Architecture

The game is built using a **Modular Class Structure** to ensure clean code and easy debugging:

| Class | Responsibility |
| :--- | :--- |
| **`Game`** | The central brain. Manages states (`menu`, `playing`, `over`), level generation, and the main loop. |
| **`Target`** | Handles rotation math, speed interpolation, and stores the array of "stuck" knives. |
| **`Knife`** | Manages individual physics, flying states, and collision detection logic. |
| **`ParticleSystem`** | Handles the visual "juice"—sparks and wood chips with gravity and decay. |
| **`AudioPlayer`** | A lightweight Web Audio API implementation for low-latency sound effects. |

### Physics Logic
The collision detection uses a simple distance-based check combined with angular tracking.
* The distance $d$ between the knife tip $(x_1, y_1)$ and the target center $(x_2, y_2)$ is calculated as:
    $$d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$$
* Once $d < \text{radius}$, the knife's relative angle is locked to the target's rotation.

---

## 🔧 Installation & Setup

1.  **Download** the `index.html` file provided in the project.
2.  **Open** the file in any modern web browser (Chrome, Firefox, Safari, or Edge).
3.  **No dependencies required.** This is pure, "vanilla" web tech—no external frameworks or CDNs.

---

## 🩹 Stability Fixes (v1.1)

* **Fixed the "Endless Freeze":** Added state guards to `handleHit()` and `handleCrash()` to prevent the game from getting stuck if two knives collide simultaneously.
* **Privacy Sandbox Support:** Wrapped `localStorage` calls in `try/catch` blocks so the game functions perfectly even in "Incognito" or restricted iframe environments.
* **Slow-Mo Reset:** Fixed a bug where failing a level during a transition would cause the main menu to run in slow motion.
* **Hardcore Balancing:** Re-tuned Hardcore mode to ensure a significant jump in difficulty compared to Classic mode.

---

*Developed with ❤️ as a polished arcade experience.*
