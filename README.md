# RASHMI.SPACE — Interactive 3D Developer Workspace & Portfolio

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js-16.4.6-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19.3.0-149ECA?style=for-the-badge&logo=react&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-0.187.0-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![React Three Fiber](https://img.shields.io/badge/R3F-9.8.2-6D4AFF?style=for-the-badge)
![GSAP](https://img.shields.io/badge/GSAP-3.15.1-88CE02?style=for-the-badge&logo=greensock&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.3.3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

**An interactive, scroll-choreographed 3D developer workspace built by [Rashmi Pathak](https://github.com/Rashmi-Pathak).**  
Featuring a bounding-box-normalized GLB laptop with live procedural display textures, a 25-key 3D walnut mechanical keyboard with Web Audio synthesis, a 3D-tilting Wooden Project Archive, and a scroll-scrubbed Journey timeline.

[Live Portfolio](https://rashmi-pathak.vercel.app) · [GitHub](https://github.com/Rashmi-Pathak/Portfolio-) · [LinkedIn](https://www.linkedin.com/in/rashmi-pathak-3a1a77240/)

</div>

---

## Table of Contents

- [Design Philosophy & Visual Tokens](#design-philosophy--visual-tokens)
- [System Architecture & Scene Graph](#system-architecture--scene-graph)
- [3D Engineering Deep Dive](#3d-engineering-deep-dive)
  - [1. 3D Laptop Pipeline, Rig Alignment & 4-Beat Scroll Choreography](#1-3d-laptop-pipeline-rig-alignment--4-beat-scroll-choreography)
  - [2. 3D Walnut Mechanical Keyboard & Web Audio Synthesis](#2-3d-walnut-mechanical-keyboard--web-audio-synthesis)
  - [3. The Wooden Project Archive & 3D Perspective Cards](#3-the-wooden-project-archive--3d-perspective-cards)
  - [4. The Journey Archive & Contact Workspace](#4-the-journey-archive--contact-workspace)
- [Scroll Engine & Performance Engineering](#scroll-engine--performance-engineering)
- [Responsive & Accessibility Architecture](#responsive--accessibility-architecture)
- [Project Structure](#project-structure)
- [Local Development](#local-development)

---

## Design Philosophy & Visual Tokens

Rather than a generic white SaaS template, **RASHMI.SPACE** is designed as one continuous, warm-lit developer studio room. Every section transitions into the next through shared background gradients, wooden framing, and consistent surface tokens defined in [`src/app/globals.css`](src/app/globals.css):

| Token | Hex | Role |
| :--- | :--- | :--- |
| `midnight` | `#171A1C` | Primary studio backdrop & deep shadow base |
| `graphite` | `#25292B` | Elevated UI panels, terminal surfaces, and cards |
| `walnut` / `dark-walnut` | `#694832` / `#453125` | Wooden desk, keyboard case, and archive card frames |
| `amber` / `soft-gold` | `#D6A15B` / `#E5B56B` | Primary highlights, timeline spine, and active states |
| `muted-sage` | `#91A58D` | Technical metadata, status indicators, and secondary accents |
| `warm-cream` / `off-white` | `#F0E7D9` / `#F5F1E9` | Editorial body copy and primary headings |

Typography is bundled locally (zero external font-network blocking) using `@fontsource-variable/space-grotesk`, `@fontsource-variable/inter`, `@fontsource-variable/jetbrains-mono`, and `@fontsource/cormorant-garamond`.

---

## System Architecture & Scene Graph

The application entry point [`src/app/page.tsx`](src/app/page.tsx) orchestrates the smooth-scroll runtime, preloader sequence, sticky navigation, spatial WebGL canvases, and ambient audio controller:

```mermaid
flowchart TD
    Page["src/app/page.tsx"] --> SmoothScroll["SmoothScroll (Lenis + gsap.ticker)"]
    Page --> ScrollProgress["ScrollProgress (Top Indicator)"]
    Page --> InitScene["InitializationScene (Intro Overlay)"]
    Page --> Navbar["Navbar (Active Section Tracker)"]
    Page --> Main["<main id='main-content'>"]
    Page --> Audio["AudioController (Ambient & SFX)"]

    Main --> S1["HeroToAboutStage (#hero / #about)"]
    Main --> S2["SkillsSection (#skills)"]
    Main --> S3["ProjectsScene (#projects)"]
    Main --> S4["JourneySection (#journey)"]
    Main --> S5["ContactScene (#contact)"]

    S1 --> Canvas1["HeroDeskLaptopCanvas (R3F)"]
    Canvas1 --> Laptop3D["HeroDeskLaptop (GLB + KTX2 + Meshopt)"]

    S2 --> Canvas2["SkillsKeyboard3D (R3F 25-Key Deck)"]
    Canvas2 --> Keycap["SkillKey (Spring Press + Orange Glow)"]
    Canvas2 --> Synth["mechanicalKeySound (Web Audio API)"]
```

---

## 3D Engineering Deep Dive

### 1. 3D Laptop Pipeline, Rig Alignment & 4-Beat Scroll Choreography

Implemented across [`src/scenes/HeroToAboutStage.tsx`](src/scenes/HeroToAboutStage.tsx), [`src/three/HeroDeskLaptopCanvas.tsx`](src/three/HeroDeskLaptopCanvas.tsx), and [`src/three/HeroDeskLaptop.tsx`](src/three/HeroDeskLaptop.tsx).

#### Asset Loading & Transcoding
- Loads `/models/laptop-v1-lod0.glb` via `GLTFLoader` configured with:
  - `KTX2Loader` using local Basis Universal transcoders served from `/basis/` (`basis_transcoder.js` + `basis_transcoder.wasm`).
  - `MeshoptDecoder` for compressed mesh geometry.
- **Full GPU Cleanup**: On unmount, traverses every `THREE.Mesh` to dispose geometries, materials, procedural `CanvasTexture` instances, and the `KTX2Loader` worker.

#### Bounding-Box Normalization & Coordinate Alignment
To guarantee exact placement on the illustrated desk mat regardless of raw GLB authoring units:
1. Computes the raw world-space `THREE.Box3` of the loaded GLTF scene and extracts `rawSize`.
2. Normalizes width uniformly using `normScale = 0.36 / rawSize.x`.
3. Recomputes `scaledBox` and shifts `model.position` to `(-scaledCenter.x, -scaledBox.min.y, -scaledCenter.z)` inside `NormalizedHeroLaptop` so the chassis bottom rests flush on `y = 0` and X/Z are centered on the origin.
4. Places a radial-gradient soft contact shadow plane (`0.4 x 0.28`) at `y = -0.001` rotated `-Math.PI / 2` on X.

#### Procedural Display Surface Alignment
- Queries the GLB rig for `model.getObjectByName("lid")` and its child `"screen"`.
- Mounts a `PlaneGeometry(0.295, 0.186)` (`LaptopDisplaySurface`) at the exact `(screenX, screenY, screenZ)` offset inside `lidNode` with `rotation.set(Math.PI / 2, 0, 0)` and `toneMapped: false`.
- Drives the screen with two live 2D `<canvas>` `CanvasTexture` surfaces:
  - **Desk State (`deskTexture`)**: Renders `rashmi-space — workspace.tsx` code editor telemetry while seated on the desk.
  - **About State (`aboutTexture`)**: Cross-fades into the full **WHO AM I?** developer profile, degree, bio, and domain cards once the laptop rotates toward the viewer.

#### 4-Beat GSAP Scroll Choreography & 360° Interactive Orbit
On desktop (`min-width: 768px`), `HeroToAboutStage` spans `360vh` with a sticky `100vh` viewport driven by a scrubbed `gsap.timeline` (`0.00 -> 1.00`):

| Scroll Progress | Beat | Spatial & Camera Behavior |
| :--- | :--- | :--- |
| `0.00 – 0.24` | **Beat 1: Hero Desk** | Laptop sits on the desk mat (`x: 0.036`, `y: -0.168`, `scale: 0.54`, `rotY: -0.44`); Hero typewriter copy & scrim fade out. |
| `0.24 – 0.50` | **Beat 2: Room Zoom** | `.room-zoom-stage` scales to `1.68` (`origin-[52%_75%]`); laptop interpolates toward center (`scale: 0.88`, `rotY: 0.28`). |
| `0.50 – 0.78` | **Beat 3: 360° Spin** | Room dims; laptop lifts along a sinusoidal Z-arc (`sin(popT * PI) * 0.09`), executes a full `Math.PI * 2` turntable spin, and expands to `scale: 1.66`. |
| `0.78 – 1.00` | **Beat 4: About Hold** | Centered giant display (`x: 0`, `y: -0.218`) with subtle `sin(elapsedTime * 0.75) * 0.003` float and an unoccluded pointer-capture 360° drag zone (`rotX` clamped to `[-0.65, 0.65]`). |

Every transform is exponentially damped in `useFrame` via `damp = 1 - Math.exp(-16 * Math.min(delta, 0.05))` for frame-rate-independent motion.

---

### 2. 3D Walnut Mechanical Keyboard & Web Audio Synthesis

Implemented across [`src/scenes/SkillsSection.tsx`](src/scenes/SkillsSection.tsx), [`src/components/skills/SkillsKeyboard3D.tsx`](src/components/skills/SkillsKeyboard3D.tsx), [`src/components/skills/SkillKey.tsx`](src/components/skills/SkillKey.tsx), and [`src/audio/mechanicalKeySound.ts`](src/audio/mechanicalKeySound.ts).

#### Procedural 25-Key Walnut Deck
- **Grid Math**: 5 ergonomic rows spanning `TOTAL_ROW_UNITS = 9.6`, with horizontal pitch `PITCH_X = 1.0`, row pitch `PITCH_Z = 0.96`, `KEY_DEPTH = 0.84`, and `KEY_GAP = 0.085`. Each key's center X is accumulated from `-TOTAL_ROW_UNITS / 2` using `slotW = skill.widthUnits * PITCH_X`.
- **Procedural Walnut Texture**: Generates a `512x256` `CanvasTexture` with organic Bezier wood grain lines (`#523726` base with alternating dark/warm-grain bands) wrapped onto an extruded rounded-rectangle walnut chassis (`createRoundedRect`).
- **Dynamic Key Light**: A dedicated `pointLight` (`#F4A261`, `distance: 2.6`, `decay: 2`) smoothly tracks the `(x, z)` coordinates of the currently active keycap.
- **Tactile Keycap Material States**:
  - Rest colors by role: `main` (`#27292D`), `special` (`#B77D70`), `function` (`#5E412F`).
  - Selected keycap transitions to warm burnt orange (`#D97736`) with `#E07A38` emissive glow, `#F4A261` rim highlight, physical downward Y-travel, and a concise `SkillTooltip` readout.

#### Zero-Asset Web Audio API Synthesis
Instead of loading external MP3/WAV files, [`src/audio/mechanicalKeySound.ts`](src/audio/mechanicalKeySound.ts) synthesizes mechanical switch acoustics in real time:
- **Gesture Unlock**: `initMechanicalAudioUnlock()` resumes the shared `AudioContext` on the first `pointerdown` or `keydown`.
- **Hover Micro-Switch Tick**: `playMechanicalHoverClick()` triggers a `triangle` oscillator sweeping `1180 Hz -> 340 Hz` over `14 ms` with a `55 ms` cooldown.
- **Key Press Thock**: `playMechanicalKeyPress()` layers a low-end `195 Hz -> 76 Hz` triangle body thock over `44 ms` with a `60 ms` cooldown so rapid clicking never clips or stacks.

---

### 3. The Wooden Project Archive & 3D Perspective Cards

Implemented across [`src/scenes/ProjectsScene.tsx`](src/scenes/ProjectsScene.tsx), [`src/components/projects/ProjectCard.tsx`](src/components/projects/ProjectCard.tsx), [`src/components/projects/ProjectThumbnail.tsx`](src/components/projects/ProjectThumbnail.tsx), [`src/components/projects/ProjectDetailsModal.tsx`](src/components/projects/ProjectDetailsModal.tsx), and [`src/data/projects.ts`](src/data/projects.ts).

- **17 Curated Projects** across 5 filterable categories (`AI / ML`, `FinTech & Finance`, `Cybersecurity`, `Full Stack`, `Creative`), including *Aegis*, *Investra*, *OBSIDIAN*, *FraudShield AI*, *Veridex*, *NeuraMesh AI*, *Design Portfolio*, and more.
- **Cursor-Tracked 3D Card Tilt**: `ProjectCard` computes normalized pointer coordinates `(px, py)` relative to `getBoundingClientRect()` and applies `perspective(1050px) rotateX(±7deg) rotateY(±8deg) translateY(-6px) scale3d(1.015, 1.015, 1.015)` directly to the DOM ref (zero React re-renders on mouse move), paired with a radial amber sheen overlay.
- **Dual Preview System**: Displays real application screenshots from `public/assets/projects/` or bespoke inline SVG architectural previews (`ProjectThumbnail`) when no screenshot is present.

---

### 4. The Journey Archive & Contact Workspace

- **The Journey Archive** ([`src/scenes/JourneySection.tsx`](src/scenes/JourneySection.tsx)):
  - Central glowing vertical amber spine (`journey-spine-glow`) scrubbed by GSAP ScrollTrigger (`scaleY: 0.12 -> 1`).
  - Alternating left/right wooden-framed cards on desktop (`md:grid-cols-[1fr_64px_1fr]`) and a left-spine stacked layout on mobile, filterable across `All`, `Experience`, `Achievements`, and `Certifications`.
  - Clicking any milestone opens [`MilestoneDetailsModal.tsx`](src/components/journey/MilestoneDetailsModal.tsx) with Escape/backdrop dismissal, body scroll lock, and `data-lenis-prevent="true"`.
- **Contact & Farewell** ([`src/scenes/ContactScene.tsx`](src/scenes/ContactScene.tsx)):
  - Features Rashmi's studio portrait (`/assets/character/contact-portrait.png`) alongside direct links for GitHub, LinkedIn, Email (`rashmipathak2006@gmail.com`), and downloadable PDF Resume (`/resume/Rashmi_Pathak_Resume.pdf`) sourced from [`src/data/profile.ts`](src/data/profile.ts).

---

## Scroll Engine & Performance Engineering

- **Lenis + GSAP Ticker Sync** ([`src/components/scroll/SmoothScroll.tsx`](src/components/scroll/SmoothScroll.tsx)): Runs Lenis (`lerp: 0.085`, `wheelMultiplier: 0.95`, `smoothWheel: true`) inside `gsap.ticker` with `gsap.ticker.lagSmoothing(0)` and `lenis.on("scroll", ScrollTrigger.update)` so WebGL cameras, pinned sections, and wheel inertia stay frame-locked.
- **Lenis Modal Isolation**: Every scrollable modal container uses `data-lenis-prevent="true"` and `overscroll-contain` so mouse-wheel and trackpad scrolling inside project/milestone modals never fights the background page scroll.
- **Viewport-Gated WebGL (`frameloop`)**: Both `HeroDeskLaptopCanvas` and `SkillsKeyboard3D` track viewport visibility via `IntersectionObserver` and toggle R3F `frameloop` between `"always"` and `"never"`, preventing offscreen 3D scenes from consuming GPU cycles.
- **DPR Capping & Compositing Hygiene**: WebGL canvases cap pixel ratio (`dpr={[1, 1.5]}` for the laptop, `dpr={[1, 1.25]}` for the keyboard) and avoid expensive `backdrop-blur` filters directly over live WebGL surfaces.

---

## Responsive & Accessibility Architecture

- **Adaptive Mobile Fallbacks**:
  - Below `768px`, `HeroToAboutStage` hides the heavy 3D laptop canvas and renders a dedicated stacked editorial About card.
  - Below `640px` (or when WebGL is unavailable), `SkillsKeyboard3D` switches from the Three.js canvas to a 25-key tactile CSS walnut deck with full press states and Web Audio SFX.
- **Reduced Motion Compliance**: [`src/hooks/useReducedMotion.ts`](src/hooks/useReducedMotion.ts) disables Lenis inertia, GSAP scroll scrubbing, 3D hover bobbing, and card tilt when `prefers-reduced-motion: reduce` is enabled.
- **Semantic Landmarks & Keyboard Support**: Proper `aria-labelledby`, `aria-pressed`, `aria-live="polite"` regions, `inert` background locking during the intro sequence, and Escape-key modal dismissal.

---

## Project Structure

```text
rashmi/
├── public/
│   ├── assets/
│   │   ├── character/          # Studio portrait & character illustrations
│   │   ├── illustrations/      # Empty-desk hero room, wooden archive & outro backdrops
│   │   └── projects/           # Project screenshots across 16+ folders
│   ├── basis/                  # Local Basis Universal KTX2 transcoder (.js / .wasm)
│   ├── models/                 # GLB 3D laptop models (laptop-v1-lod0.glb)
│   └── resume/                 # Rashmi_Pathak_Resume.pdf
├── src/
│   ├── animation/              # GSAP ScrollTrigger registration helper
│   ├── app/                    # Next.js App Router entry (layout.tsx, page.tsx, globals.css)
│   ├── audio/                  # Web Audio API mechanical switch synthesizer
│   ├── components/
│   │   ├── audio/              # Ambient sound toggle
│   │   ├── journey/            # JourneyHeader, Filter, Timeline, Nodes, Cards, Modal
│   │   ├── navigation/         # Sticky Navbar & top ScrollProgress bar
│   │   ├── projects/           # Wooden ProjectCard, Thumbnail, Filter, DetailsModal
│   │   ├── scroll/             # Lenis + GSAP ticker SmoothScroll wrapper
│   │   ├── skills/             # SkillsKeyboard3D, SkillKey, SkillTooltip
│   │   └── ui/                 # Brand SVG icons
│   ├── data/                   # Typed single sources of truth (profile, skills, projects, journeyData)
│   ├── hooks/                  # useAudio, useReducedMotion, useScrollProgress
│   ├── scenes/                 # HeroToAboutStage, SkillsSection, ProjectsScene, JourneySection, ContactScene
│   └── three/                  # HeroDeskLaptopCanvas & HeroDeskLaptop (GLB rig + screen projection)
├── next.config.ts
├── eslint.config.mjs
└── package.json
```

---

## Local Development

### Prerequisites
- **Node.js** `v20+`
- **pnpm** (`packageManager: pnpm@12.14.0`)

### Setup & Commands

```bash
# 1. Clone the repository
git clone https://github.com/Rashmi-Pathak/Portfolio-.git
cd Portfolio-

# 2. Install dependencies
pnpm install

# 3. Start the development server (webpack)
pnpm run dev

# 4. Run linting and TypeScript checks
pnpm run lint
pnpm exec tsc --noEmit

# 5. Create an optimized production build
pnpm run build
```

---

<div align="center">

Built by **Rashmi Pathak** · B.Tech Information Technology (2024–2028)

</div>
