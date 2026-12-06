# Shoe Finder

A 3D shoe browsing experience built with React Three Fiber. Explore collections of sneakers in an interactive spherical grid with smooth camera animations, shader-driven holographic cards, filtering, and zoom controls.

> **Project Context:** This is a small experimental prototype exploring an interactive 3D product-discovery UI for a sneaker e-commerce concept — built as a modular front-end piece that can be integrated into a larger storefront.

## Live Preview

**[View Live Demo](https://raghavan05.github.io/Shoe-finder/)**

## Screenshots

### 3D Sneaker Grid Overview
![Shoe Finder 3D Grid Overview](./screenshots/grid-overview.png)

### Collection & Brand Filtering
![Shoe Finder New Balance Collection](./screenshots/collection-filter.png)

## Tech Stack

- **Next.js 16** (Pages Router, static export)
- **React 19**
- **React Three Fiber + Drei** — 3D rendering, textures, and camera rig
- **Custom GLSL Shaders** — Topographic background & holographic card effects
- **Framer Motion** — UI animations (Dynamic Island control bar)
- **Tailwind CSS v4**
- **Leva** — Debug controls

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Production build & static export (`./out`) |
| `npm run lint` | Run ESLint |
| `npm run format` | Format with Prettier |

## Project Structure

```
src/
├── components/
│   ├── grid/              # 3D grid internals
│   │   ├── ShoeGrid.jsx   # Main orchestrator
│   │   ├── ShoeTile.jsx   # Individual 3D shoe tile
│   │   ├── GridCanvas.jsx # Grid layout + time-sliced mounting
│   │   ├── Rig.jsx        # Camera controls (drag/zoom)
│   │   ├── gridState.js   # Shared state + helpers
│   │   └── gridConfig.js  # Grid configuration
│   ├── GridUI.jsx         # Dynamic Island control bar
│   ├── MiniMap.jsx        # Navigation minimap
│   ├── Header.jsx         # Top header
│   ├── HoloCardMaterial.js # Holographic card shader material
│   ├── TopologyBackground.jsx # Animated topographic shader background
│   └── CloseButton.jsx    # 3D close button overlay
├── pages/
│   └── index.js           # Entry point
├── shaders/               # GLSL vertex & fragment shaders
└── styles/                # Global CSS
```

## Author

Created and maintained by **[Raghavan05](https://github.com/Raghavan05)**.
