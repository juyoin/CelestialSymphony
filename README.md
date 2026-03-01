# CelestialSymphony

CelestialSymphony is a browser-based, single-file simulation that turns orbital motion into both **visual patterns** and **sound**.

It renders planets orbiting a central sun on an HTML canvas, then maps each planet's motion to a Web Audio oscillator so you can *hear* how the system evolves.

## What the program does

- Simulates planets moving under gravity toward a fixed central sun.
- Draws each planet with a glowing body and a trailing orbit path.
- Generates a subtle starfield background for depth.
- Produces audio per planet using Web Audio (`OscillatorNode` + `GainNode`).
- Lets you interactively alter the system in real time.

## Core concepts

### 1. Physics loop

The simulation uses a fixed time-step integration approach:

- `FIXED_DT` controls the stable physics step size.
- Frame-to-frame elapsed time is accumulated.
- Physics updates run in a `while` loop until the accumulator is consumed.

This keeps behavior more stable than using variable `delta` directly per frame.

### 2. Orbital dynamics

For each planet, the app computes:

- Vector toward the sun (`dx`, `dy`)
- Distance and inverse-square gravitational force
- Resulting acceleration and velocity updates
- New position update from velocity

Planets also keep a short history of positions (`trail`) to draw orbit lines.

### 3. Audio mapping

Each planet can own:

- An oscillator (`sine` wave)
- A gain node (volume control)

During updates, the app maps orbital behavior to sound:

- Angular-like speed influences oscillator frequency (pitch)
- Velocity energy influences gain (loudness)

So faster / tighter orbital motion tends to produce brighter, more intense tones.

## User interface and controls

The app has a left sidebar and main canvas area.

### Sidebar controls

- **Time Scale** slider: slows down or speeds up simulation time (`0.1×` to `50×`)
- **✨ New Planet**: adds a random orbiting body
- **Reset Cosmos**: clears and reseeds a curated starting system
- **Planet list**: shows current planets and allows removing individual bodies

### Canvas interaction

- **Click planet + drag**: nudges orbital velocity (changes trajectory)
- **Click empty space**: spawns a new planet and lets you drag to set initial motion

### Keyboard shortcuts

- **R**: reset system
- **+ / =**: increase time scale
- **-**: decrease time scale

## File structure

This repository currently contains one app file and this documentation:

- `index.html` — complete UI, rendering, physics, and audio logic
- `README.md` — usage and architecture explanation

## How to run locally

Because audio/browser APIs can be restricted from local `file://` URLs, run it through a local server:

```bash
python3 -m http.server 4173
```

Then open:

```text
http://127.0.0.1:4173/index.html
```

## Notes and behavior details

- Audio initializes on first pointer interaction to satisfy browser autoplay policies.
- Resizing the window updates canvas dimensions and simulation center.
- Planets that get extremely close to the sun stop receiving force updates (simple guard).
- Trails are capped to a fixed length for performance and visual clarity.

## Why this project is useful

CelestialSymphony is a compact demo of how to combine:

- realtime animation (`requestAnimationFrame`)
- numerical simulation (gravity and integration)
- audio synthesis (Web Audio)
- interactive UI controls

It can serve as a creative coding experiment, a teaching aid, or a starting point for more advanced orbital music systems.
