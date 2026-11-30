# ASE Club NMIT — About Page

Official **About Us** web page for the **Advanced Software Engineering (ASE)** student club at **Nitte Meenakshi Institute of Technology (NMIT), Bengaluru**. Built with vanilla HTML, CSS, and JavaScript featuring a dark-and-amber (`#FFB800`) aesthetic, dual-layered slanted wireframe grid, floating glass pill navigation, and an interactive `mix-blend-mode: difference` cursor X-ray lens.

---

## Features

- **Enigma-Inspired Hero & Cursor X-Ray Lens:** Giant italicized `ASE` display lockup (`ADVANCED SOFTWARE ENGINEERING · NMIT`) paired with a smooth `requestAnimationFrame` circular inversion lens (`#cursor-lens`) that expands and inverts typography and wireframe layers on hover.
- **Dual-Layer Wireframe Grid:** Orthogonal and `-8deg` tilted amber blueprint grids (`#FFB800`) across a deep obsidian background (`#0A0A0B`).
- **Floating Glass Pill Navigation:** Responsive capsule navbar with backdrop blur, scroll progress bar (`#bar`), active amber pill indicator, and mobile drawer toggle.
- **Interactive Card Spotlights & 3D Tilt:** Pointer-tracked radial border/surface glow and subtle 3D perspective tilt across all value, "Why Join", and team domain cards.
- **Dynamic Events Showcase & Lightbox:** Auto-rotating tabbed showcase (pauses on hover) with event metadata, fallback poster generator, and full-screen click-to-zoom lightbox (`Escape` or click to close).
- **Data-Driven Team & Stats:** Automatically computes total featured events, domains, and core member counts with smooth scroll-triggered count-up animations.
- **Accessibility & Motion Respect:** Automatically disables heavy cursor/tilt animations when `prefers-reduced-motion: reduce` or coarse touch pointers are detected.

---

## Project Structure

```text
├── about.html                  # Main semantic markup & section layout
├── about.css                   # Theme variables, wireframe grids, pill nav, lens & card animations
├── about.js                    # Events/team data store, DOM rendering, lens & tilt physics
└── images/
    ├── events/
    │   ├── code-conspiracy.png
    │   ├── i-solve.png
    │   ├── vibecraft.png
    │   └── recruitment.png
    └── team/
        └── <first-last>.jpg    # Auto-slugified member avatars (falls back to initials)
