# Liquid Optics Studio — True 3D Liquid Glass

> **Physically-inspired 3D Liquid Glass UI engine** powered by real-time WebGL Signed Distance Fields (SDF), Snell's Law refraction, chromatic dispersion, Fresnel rims, and spring-physics 3D parallax — **made by [Hasib (HM-dev3)](https://github.com/HM-dev3)** and free for everyone to use.

[![License: MIT](https://img.shields.io/badge/License-MIT-9E1B3B.svg)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-0A0A0C.svg)](#quick-start)
[![WebGL](https://img.shields.io/badge/Engine-WebGL%20%2B%20CSS%203D-FFFFFF.svg)](#features)

![Liquid Optics Studio Showcase](assets/showcase.png)

---

## Live Customization Demo

Watch how **Optics Studio** lets you tune refractive index (IOR), glass thickness, bevel curvature, chromatic dispersion, frost blur, tint absorption, 3D tilt, and stage backgrounds in real time — then export clean, production-ready code with one click:

![Liquid Optics Studio Live Customization](assets/demo.gif)

> Full-resolution MP4 clip: [`assets/demo.mp4`](assets/demo.mp4)

---

## Sample Screenshots

### 1. Real-Time Optics Studio & Customizer
Fine-tune every physical and visual parameter on **All** buttons at once or per individual button (`1. Prism`, `2. Hydro`, `3. Velvet`):

![Optics Studio Customizer](assets/optics-studio.png)

### 2. Optical Presets & ISO-12233 Refraction Test Chart
Switch instantly between built-in optical presets (**Crown Glass**, **Pure Water Drop**, **Burgundy Sapphire**, **Frosted Quartz**, **Heavy Crystal**) and test real-time refraction over **Swiss Grid**, **Test Chart**, **Burgundy Silk**, and **Monochrome** stages:

![Burgundy Sapphire Preset on Test Chart](assets/presets-sapphire.png)

### 3. One-Click Clean Code Export
Export either a drop-in **Component Snippet** or a **Standalone HTML** file containing only your customized Liquid Glass buttons and the lightweight WebGL engine — with zero studio UI attached:

![Export Liquid Glass Code Modal](assets/export-code.png)

---

## Features

- **True WebGL SDF Refraction:** Computes surface normals from an analytical rounded-box / organic liquid SDF and applies Snell's Law (`refract()`) with per-channel RGB chromatic dispersion.
- **3 Distinct Glass Archetypes:**
  - **01 · Prism Lens (`Crown Glass`)** — Crisp multi-layer 3D depth with sharp rim highlights.
  - **02 · Hydro Drop (`Blown Liquid`)** — Organic capillary surface waves, magnetic cursor pull, and interactive click ripples.
  - **03 · Velvet Crystal (`Chamfered Sapphire`)** — Dual chamfered ridge with directional specular glint sweep.
- **Beer-Lambert Tint & Edge Absorption:** Realistic color absorption thicker at curved bevels and edges.
- **Spring-Physics 3D Parallax:** Configurable tilt strength, spring stiffness, damping, and floating Z-depth text parallax.
- **Free Drag Mode:** Grab and drag any glass button across live backgrounds, grids, and typography to inspect real-time refraction.
- **Zero Dependencies:** Everything runs in a single self-contained [`index.html`](index.html) file.

---

## Customizable Parameters

| Category | Controls |
| :--- | :--- |
| **Optics** | Refractive Index (`IOR 1.05–2.40`), Glass Thickness / 3D Depth (`4–40px`), Bevel Curvature, Chromatic Dispersion, Surface Frost / Blur, Caustic Glow Intensity |
| **Material** | Glass Tint Swatches & Custom Color Picker, Edge Absorption / Tint Density, Specular Gloss, Fresnel Rim Brightness, Cursor-Following Light or Manual Azimuth & Elevation |
| **Shape & Motion** | Floating 3D Label, Width, Height, Corner Radius, Text Z-Depth Parallax, 3D Tilt Strength, Spring Stiffness, Spring Damping, Ripple & Liquid Motion |
| **Stage & Export** | 4 Live Backgrounds, 5 Optical Presets, Free Drag Mode, Copy Config JSON, Export Component Snippet / Standalone `.html` |

---

## Quick Start

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/HM-dev3/liquid-glass.git
   ```
2. **Open [`index.html`](index.html)** directly in any modern browser (Chrome, Edge, Safari, Firefox).
3. **Customize** any button in **Optics Studio**, test refraction with **Free Drag**, and click **Export Code** to copy or download your ready-to-use component.

### Using Exported Snippets with a Live Backdrop
If you export a **Component Snippet** into your own site, you can optionally bind any `<canvas>`, `<img>`, or `<video>` element as the live refraction source:

```js
window.LiquidGlass.setBackdrop(document.querySelector('#my-background-canvas'));
```

---

## Author & License

Made by **Hasib** — [@HM-dev3](https://github.com/HM-dev3)

Released under the [MIT License](LICENSE). Free for personal and commercial use.
