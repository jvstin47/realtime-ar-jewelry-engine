# 💎 Real-Time In-Browser AR Jewelry Virtual Try-On Engine

[![Three.js](https://img.shields.io/badge/Three.js-r160-black?style=flat-square&logo=three.js&logoColor=white)](https://threejs.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-FaceMesh-00f3ff?style=flat-square&logo=google&logoColor=black)](https://developers.google.com/mediapipe/solutions/vision/face_landmarker)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](LICENSE)
[![Zero Build](https://img.shields.io/badge/Dependencies-Zero_Build_Step-f59e0b?style=flat-square)](#)

A high-performance, real-time augmented reality virtual try-on engine running entirely inside the web browser. Combines Google MediaPipe FaceMesh 468-point facial landmark estimation with Three.js hardware-accelerated WebGL rendering to anchor 3D jewelry assets (earrings, necklaces) onto live webcam streams with sub-millimeter kinematic tracking.

---

## 🌟 Key Features

* **Real-Time Landmark Kinematics:** 468-point facial topology estimation tracking earlobes, jawline, and clavicle anchor points with zero server-side roundtrips.
* **Photorealistic 3D Physically-Based Rendering (PBR):** Renders high-poly GLB models with metallic reflections, roughness, and dynamic lighting.
* **State Recovery Machine:** Implements predictive state filters (`STABLE`, `TRACKING`, `PREDICTED`, `OCCLUDED`, `LOST`) to maintain stability during rapid head rotations and transient occlusions.
* **Interactive Calibration Toolbox:** On-screen draggable glassmorphic calibration panel allowing real-time tuning of 3D offsets, scaling matrices, and rotation angles.
* **Telemetry & Debug HUD:** Real-time tracking telemetry displaying frame latency, FPS, landmark confidence, and orientation matrices.
* **Zero Build Step:** Built with native ES Modules, import maps, and vanilla JavaScript—runnable directly from any static web server.

---

## 📁 Repository Structure

```text
├── Assets/
│   ├── 3d-chain-necklace.glb          # Metallic chain necklace 3D asset
│   ├── 3d-earring.glb                 # Classic earring 3D asset
│   ├── 3d-gold-necklace.glb           # Gold pendant necklace 3D asset
│   ├── 3d-jewelry-earring.glb         # Diamond drop earring 3D asset
│   └── 3d-jewelry-earring-2.glb       # Chandelier earring 3D asset
├── index.html                         # Unified AR pipeline, WebGL renderer & UI
├── .gitignore                         # OS & editor ignore rules
└── LICENSE                            # MIT License
```

---

## 🚀 Quick Start

No Node.js or build steps required. Serve the files using any local web server:

```bash
# Clone the repository
git clone https://github.com/jvstin47/realtime-ar-jewelry-engine.git
cd realtime-ar-jewelry-engine

# Start a local HTTP server
python3 -m http.server 8080
# Or using Node
npx serve .
```

Open `http://localhost:8080` in Chrome, Safari, or Edge and allow camera permissions.

---

## ⌨️ Keyboard Shortcuts & Controls

| Shortcut | Action |
| :--- | :--- |
| <kbd>C</kbd> | Toggle Calibration Toolbox |
| <kbd>D</kbd> | Toggle Telemetry Debug Panel |
| <kbd>Space</kbd> | Freeze / Unfreeze Current Frame |
| <kbd>1</kbd>–<kbd>5</kbd> | Switch between 3D Jewelry Models |

---

## 📄 License

This project is licensed under the [MIT License](LICENSE) — Copyright (c) 2026 Justin Joe Mathew.
