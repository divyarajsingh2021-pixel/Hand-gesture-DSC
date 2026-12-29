# GestureForge (`Hand-gesture-DSC`)

Real-time browser hologram & air-drawing interface powered by **Three.js (r128)**, **MediaPipe Hands**, and HTML5 Canvas. Everything runs client-side in a single `index.html` file with zero backend or build step.

## Features

- **Dual-hand tracking** (`maxHands: 2`) using MediaPipe Hands directly in the browser.
- **Air Draw System** — color swatches, adjustable brush size (`2–28`), glow intensity (`0–100`), eraser, undo/redo, clear, and save artwork.
- **Object Forge** — spawn up to `12` 3D shapes (Cube, Sphere, Torus, Cone, Pyramid, Torus Knot) on a Three.js overlay, with toggles for **Anti-Gravity**, **Hand Mask**, and **Energy Beams**.
- **HUD & status bar** — live readouts for detected hands, active gesture, mode, FPS, object count, state, and charge power, plus collapsible side panels.
- **Client-side privacy** — webcam frames stay in the browser and are never uploaded.

## Gestures

| Gesture | Action |
| --- | --- |
| **Point** (index raised) | Draw glowing strokes in the air |
| **Palm** (all fingers spread) | Pause drawing / neutral cursor |
| **Fist** | Grab, move, and spin a nearby 3D object by twisting your wrist |
| **Pinch** | Erase nearby strokes, or release quickly after grabbing to throw |
| **Dual Pinch** | Pinch with both hands and pull apart / together to stretch the active object |
| **Power Pose** | Hold both closed/cupped hands together to charge an energy orb, pull apart to release |

## Running Locally

Camera access (`getUserMedia`) works on `http://localhost` or HTTPS:

```bash
git clone https://github.com/divyarajsingh2021-pixel/Hand-gesture-DSC.git
cd Hand-gesture-DSC
python -m http.server 8000
```

Open `http://localhost:8000` in Chrome/Edge and click **Activate Camera**.

## Structure

```text
Hand-gesture-DSC/
├── index.html   # Self-contained app (UI, styles, Canvas + Three.js + MediaPipe logic)
└── README.md
```

## Notes

- Loads Three.js (`r128`), MediaPipe Hands, and Google Fonts from CDNs, so an internet connection is needed on first load.
- Add a `LICENSE` file if you want to specify licensing terms explicitly.
