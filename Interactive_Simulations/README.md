# 🎮 Interactive Simulations & Physics Engines

A space dedicated to real-time interactive physics, game-loop architecture, and agent-based computational modeling.

| Project | What it simulates | Built with |
| :--- | :--- | :--- |
| **[🌊 1D Wave Propagation Simulator](./NetLogo_Wave_Simulator/)** | Waves and resonance on a string of coupled oscillators | NetLogo |
| **[🕹️ Classic Pong](./Pong.py)** | Real-time 2D motion and elastic collisions | Python, `pygame` |

---

## 🕹️ Classic Pong: Real-Time 2D Kinematics Engine

### 💡 Inspiration & Motivation
To truly understand how game engines and real-time graphics work under the hood, I wanted to go back to the origins of the medium and rebuild the mechanics of the game that launched the industry: **Pong (1972)**.

Driven by curiosity to explore the `pygame` library, this project was developed as a hands-on exploration of real-time event handling, frame-rate-independent physics loops, and 2D kinematics, developed through an iterative coding workflow assisted by AI tools for scaffolding and debugging.

### Physics & Technical Concepts Implemented
* **The Core Game Loop:** Managing the continuous sequence of **Event Polling $\rightarrow$ State Update $\rightarrow$ Screen Render** at a fixed frame rate (FPS).
* **2D Kinematics:** Discrete time-stepping position updates for moving entities:
  $$\vec{r}(t + \Delta t) = \vec{r}(t) + \vec{v}\Delta t$$
* **Elastic Collision Mechanics:** 
  * Inversion of velocity components upon impact with top/bottom boundaries ($v_y \rightarrow -v_y$).
  * Momentum reflection and response mechanics when the ball contacts the player and opponent paddles ($v_x \rightarrow -v_x$).
* **State & Score Tracking:** Bounding-box detection for scoring zones and automated ball respawn with reset velocity vectors.

### Tech Stack
* **Language:** Python
* **Library:** `pygame`

### How to Run the Game
1. **Install dependencies:**
   ```bash
   pip install pygame
   ```
2. **Run the script:**
   ```bash
   python Pong.py
   ```

---

## 🌊 1D Wave Propagation Simulator (Coupled Oscillators)

An agent-based simulation of wave propagation in a 1D elastic medium, developed using **NetLogo**. Instead of using traditional array iterations to solve the wave equation, this model uses individual agents acting as coupled harmonic oscillators to visually simulate a physical string and resonance patterns.

**Key Concepts:** Agent-Based Modeling (ABM), Coupled Oscillators, Driven Harmonic Motion, Damping.

### How to Run the Simulation
1. Open `coupled_oscillators_wave.nlogox` in NetLogo.
2. Click **setup**, then **go**.
3. Move the friction, frequency and amplitude sliders to see how the wave changes.

📂 **[Click here to view the project details, parameter configurations, and source code](./NetLogo_Wave_Simulator/)**
