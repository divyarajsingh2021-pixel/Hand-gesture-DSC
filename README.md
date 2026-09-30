# Hand Gesture Control & Vision Interface (DSC) ✋ ⚡

> **Real-Time Optical Hand Gesture Tracking & Touchless System Navigation in the Browser**

[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5 WebRTC](https://img.shields.io/badge/HTML5-WebRTC%20Camera-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://webrtc.org/)
[![Computer Vision](https://img.shields.io/badge/Vision-Hand%20Landmarks-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://developers.google.com/mediapipe)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

---

## 🌟 Overview

**Hand Gesture DSC** is a lightweight, high-performance touchless interaction engine that transforms any standard webcam into a real-time gesture controller. 

By tracking **21 three-dimensional skeletal hand landmarks** directly inside the browser, the system translates physical finger orientations, palm vectors, and dynamic motions into smooth computer actions (cursor navigation, clicking, media playback, and UI manipulation) without requiring specialized hardware or wearable sensors.

---

## ✨ Key Features

* 🖐️ **21-Point Skeletal Tracking:** High-precision real-time detection of knuckles, fingertips, palm center, and wrist coordinates.
* ⚡ **Ultra-Low Latency (60 FPS):** Hardware-accelerated canvas rendering optimized for real-time responsiveness on low-power devices.
* 🎯 **Dynamic Gesture Vocabulary:**
  * ☝️ **Point & Hover:** Air-cursor navigation and spatial pointing.
  * 🤏 **Pinch / Grab:** Drag-and-drop objects and precise item selection.
  * ✊ **Fist:** Lock cursor, mute, or hold state.
  * ✋ **Open Palm:** Pause/Play media or reset viewport.
  * 👍 **Thumbs Up / Down:** Confirmation toggles and volume control.
  * ✌️ **Peace / Victory:** Mode switching and shortcut triggers.
  * ↔️ **Air Swipes:** Presentation slide navigation and tab flipping.
* 🔒 **100% Client-Side Privacy:** Video feeds are processed entirely in local browser memory via WebRTC; zero video frames are recorded or transmitted to remote servers.

---

## 🏗️ Architecture & How It Works┌─────────────────────────────────────────────────────────────┐ │ Webcam Stream (WebRTC) │ └──────────────────────────────┬──────────────────────────────┘ │ (60 FPS Video Frames) ▼ ┌─────────────────────────────────────────────────────────────┐ │ Hand Landmark Extraction Engine │ │ (21 3D Spatial Skeletal Coordinates) │ └──────────────────────────────┬──────────────────────────────┘ │ (X, Y, Z Coordinate Arrays) ▼ ┌─────────────────────────────────────────────────────────────┐ │ Geometric Vector & Angle Classifier │ │ - Euclidean distance between thumb & index │ │ - Finger joint flexion & extension angles │ │ - Velocity vector calculation (Air Swipes) │ └──────────────────────────────┬──────────────────────────────┘ │ ▼ ┌─────────────────────────────────────────────────────────────┐ │ Event Dispatcher & Actions │ │ • Touchless Cursor • Click / Drag • UI Triggers │ └─────────────────────────────────────────────────────────────┘
---

## 🛠️ Technology Stack

| Component | Technology |
| :--- | :--- |
| **Core Language** | Vanilla JavaScript (ES6+), Modular Architecture |
| **Rendering** | HTML5 Canvas 2D API / WebGL |
| **Camera Feed** | WebRTC `navigator.mediaDevices.getUserMedia` |
| **Tracking Pipeline** | Optical Landmark Recognition & Geometric Angle Vectors |
| **Styling & UI** | CSS3 Glassmorphism UI, Responsive Viewports |

---

## 🚀 Quickstart & Setup

No complex setup, build steps, or backend servers required!

### Option 1: Run Locally
```bash
# 1. Clone the repository
git clone https://github.com/divyarajsingh2021-pixel/Hand-gesture-DSC.git
cd Hand-gesture-DSC

# 2. Open in browser (or use Live Server)
# Simply double-click index.html or run:
npx serve .Hand-gesture-DSC/
├── index.html              # Main viewport & camera canvas container
├── style.css               # Futuristic HUD styling & dark theme UI
├── script.js               # Landmark parsing, gesture math & event handlers
├── assets/                 # Demo icons and visual feedback overlays
└── README.md               # Project documentation
🎮 Supported Gestures & Action Mapping
Gesture	Landmark Condition	Triggered Action
Index Point	Index extended, all other fingers closed	Move Air Cursor
Pinch	Distance (Thumb Tip, Index Tip) 
<
30
px
<30px	Mouse Click / Pick Object
Fist	All 4 fingertips curled to palm	Hold / Drag / Mute
Open Palm	All 5 fingers extended	Pause / Reset Canvas
Swipe Right	Fast horizontal displacement 
+
Δ
𝑋
+ΔX	Next Slide / Tab
Swipe Left	Fast horizontal displacement 
−
Δ
𝑋
−ΔX	Previous Slide / Tab
🔮 Future Roadmap
 Multi-hand simultaneous tracking (2-player interactive canvas).
 3D virtual object rotation using pinch-to-zoom depth vectors (
𝑍
Z-axis).
 Custom gesture recording & user-defined macro training.
 Direct integration with presentation tools (reveal.js / PPT web remotes).
👤 Author

Divyaraj Singh Chundawat

GitHub: @divyarajsingh2021-pixel
Email: divyarajsingh2021@gmail.com
📜 License

This project is licensed under the MIT License — feel free to use, modify, an
