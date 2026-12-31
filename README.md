# GONAWORLD

> **One duel. Three interconnected worlds. Total team warfare.**

![GONAWORLD Twilight Forest Key Art](./showcase/forest_lake.jpg)

**GONAWORLD** is an original, real-time **3v3 asymmetric multiplayer anime action game** currently in active development.

Unlike traditional arena fighters where everyone shares the same screen, every player on a squad operates inside a **different interconnected realm**—all synchronized live. Victory takes timing, intuition, coordination, and breaking the opposing team before they break you.

---

## The Vision

- **Asymmetric 3v3 Co-op:** Three distinct roles on each team—frontline duel, world exploration, and tactical support—feeding into a single live match.
- **High-Stakes Anime Craft:** A painterly twilight forest-and-shrine aesthetic paired with dynamic elemental VFX, hitstop impact frames, and synthesized audio feedback.
- **Instant Browser Multiplayer:** Engineered for zero-install play directly in the browser with real-time team rooms and AI backfill.
- **From Vertical Slice to 3D:** Built iteratively from a playable prototype toward rigged 3D skeletal combat and cinematic execution cameras.

---

## Technology Highlights

- **3D Asset Pipeline — Blender 5.1 (Python `bpy`):** Procedural headless modeling, PBR & emissive material authoring, keyframe animation, EEVEE preview rendering, and glTF 2.0 (`.glb`) export.
- **Interactive 3D & Rendering — Three.js + HTML5 Canvas:** `GLTFLoader`, `AnimationMixer`, `UnrealBloomPass` post-processing, ACES Filmic tone mapping, particle systems, and parallax camera choreography.
- **Real-Time Networking — Node.js + Socket.IO:** Authoritative room-based server synchronizing match state, role slots, team balancing, and cross-world events at low latency.
- **Client Architecture — React 18 + TypeScript + Vite:** Typed UI state, responsive battle HUD, and zero-dependency procedural sound effects via the **Web Audio API**.

---

## 3D Pipeline Preview

![Blender 5.1 Cursed Shrine Asset Preview](./showcase/cursed_shrine.png)

*Procedural shrine & floating cursed blade authored, animated, and exported to `.glb` via Blender 5.1 Python scripting.*

---

## Repository Status

`In Active Development` — **Public Showcase**.  
Core gameplay source code, match logic, and Blender source files are intentionally kept private until release to protect original mechanics and assets during active development.

*Playtest builds, trailers, and technical deep-dives will be published here as milestones ship.*

---

© Simran Kaur — All rights reserved.
