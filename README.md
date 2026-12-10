# Liquid Glass System v3.0

> Real-time **WebGL liquid glass** UI system in a **single HTML file**: true Snell's-law refraction, chromatic dispersion, Fresnel rims, spring physics, 8 hand-tuned presets and one-click code export. No dependencies, no subscription, free forever. Made by [Hasib (HM-dev3)](https://github.com/HM-dev3).

[![License: MIT](https://img.shields.io/badge/License-MIT-9E1B3B.svg)](LICENSE)
[![Dependencies: 0](https://img.shields.io/badge/Dependencies-0-0A0A0C.svg)](#quick-start)
[![Engine: WebGL](https://img.shields.io/badge/Engine-WebGL-10B981.svg)](#features)

<p align="center">
  <a href="https://buymeacoffee.com/Lite.Wallpaper">
    <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20this%20project-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black&labelColor=0b0b0b" alt="Buy Me a Coffee" height="48" />
  </a>
  <br />
  <sub>Free and open source. If this project helps you, a coffee keeps it growing. Thank you!</sub>
</p>
![Liquid Glass Studio](assets/01-studio-ui.jpg)

## Launch film

![Launch film preview](assets/demo.gif)

Full 49 s, 1080x1920, 60 FPS film with voiceover: [`assets/demo.mp4`](assets/demo.mp4)

## Quick start

1. Download [`index.html`](index.html).
2. Open it in any modern browser (Chrome, Edge, Firefox, Safari).
3. Tune the glass in the inspector, then export the code you need.

No build step, no npm install, no network requests.

## Features

- **Real refraction, not a blur.** Surface normals from analytical SDFs drive Snell's-law `refract()` with per-channel RGB dispersion.
- **Complete component set.** Search bar, hero card, segmented control, buttons, slider, switch and a spring-physics dock with a stretching lens bubble.
- **8 hand-tuned presets.** Obsidian, iOS Bubble, Crystal, Hydro, Burgundy, Frosted, Daylight and Feather Eco, with automatic light/dark polarity.
- **Live customization.** Refractive index, thickness, dispersion, bubble size, accent color and knob shape update instantly.
- **4-format export.** Copy as HTML, React, Tailwind or JSON.
- **0% idle GPU.** Renders on demand, and adapts resolution on budget phones and old laptops.
- **Zero dependencies.** One self-contained file.

## Screenshots

### Single self-contained file
![Single file](assets/02-single-file.jpg)

### 8 optical presets
![Presets](assets/03-presets.jpg)

### Daylight Pearl (light polarity)
![Daylight Pearl](assets/04-daylight-pearl.jpg)

### Live customization inspector
![Customization](assets/05-customization.jpg)

### Free and open source
![Finale](assets/06-github-finale.jpg)

## Optics parameters

| Parameter | Effect |
| :--- | :--- |
| IOR | Refractive index, how strongly the background bends |
| Thickness | 3D glass depth in px |
| Dispersion | Chromatic RGB separation at the edges |
| Frost | Surface blur amount |
| Bubble W/H | Size of the sliding lens |
| Accent | Active-state color |

## License

MIT, see [LICENSE](LICENSE). Free for personal and commercial use.

---

## Support the Project

This project is free and open source, built and maintained independently. If it saves you time or you simply enjoy it, you can support its development with a coffee. Every contribution, big or small, directly funds new features, testing and maintenance.

<p align="center">
  <a href="https://buymeacoffee.com/Lite.Wallpaper">
    <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20this%20project-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black&labelColor=0b0b0b" alt="Buy Me a Coffee" height="52" />
  </a>
</p>

**Thank you very much to everyone who supports this work, shares it, reports issues or leaves a star. You make it possible.**
