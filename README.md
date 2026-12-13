# Dev Gangwar — Interactive 3D Developer Portfolio

An interactive, scroll-driven **3D Developer Portfolio** built with **React 18, TypeScript, Vite, Three.js, React Three Fiber, Rapier 3D Physics, and GSAP**. Designed to showcase my **Java Full Stack** engineering work (`Spring Boot`, `React.js`, `Next.js`, `PostgreSQL`, `Redis`) through a responsive, 60fps 3D web experience across desktop, tablet, and mobile devices.

---

## Table of Contents

- [Key Features](#key-features)
- [Tech Stack & Dependencies](#tech-stack--dependencies)
- [Project File Structure](#project-file-structure)
- [Public Assets & Resources](#public-assets--resources)
- [End-to-End Application Workflow](#end-to-end-application-workflow)
- [3D Character & Animation Pipeline](#3d-character--animation-pipeline)
- [Physics Tech Stack Section](#physics-tech-stack-section)
- [Performance Optimizations & Engineering Fixes](#performance-optimizations--engineering-fixes)
- [Featured Projects Showcased](#featured-projects-showcased)
- [Local Development & Build Commands](#local-development--build-commands)
- [Contact & Links](#contact--links)
- [Credits & Attribution](#credits--attribution)

---

## Key Features

- **Real-Time 3D Developer Workstation**: Draco-compressed `.glb` character scene with custom PBR materials (`MeshStandardMaterial`), HDRI environment lighting (`RGBELoader`), mouse/touch head-bone tracking (`spine006`), filtered skeletal typing animations, and interactive eyebrow hover reactions.
- **Scroll-Driven Camera & Scene Choreography**: Multi-stage `GSAP ScrollTrigger` + `ScrollSmoother` timelines that animate camera zoom, character rotation, monitor reveal, and screen-light glow smoothly as the user scrolls through Landing, About, and What I Do.
- **Interactive 3D Physics Tech Stack**: 30 textured tech spheres powered by `@react-three/rapier` (WASM 3D physics) in zero gravity with central attraction forces and real-time pointer repulsion.
- **Fully Responsive Across Desktop & Mobile**: Separate camera framing (`Scene.tsx`, `resizeUtils.ts`), mobile accordion cards in `WhatIDo`, readable text-over-dimmed-model transitions in `About`, and touch-swipe project carousel navigation.
- **Custom Shooting-Star Neon Cursor**: Desktop-only 2D Canvas trail and click spark system (`Cursor.tsx`) automatically disabled on touch screens (`(pointer: coarse)`).
- **Preloader with Lazy Code Splitting**: `React.lazy` + `Suspense` splitting with a percentage-driven loading screen (`LoadingProvider`) that reveals hero typography once 3D shaders and assets are compiled.

---

## Tech Stack & Dependencies

| Layer | Technologies Used | Purpose |
| :--- | :--- | :--- |
| **Frontend & Language** | React `18.3.1`, TypeScript `5.5.3`, HTML5, CSS3 | Component architecture, hooks, Context API, strict typing |
| **Build & Tooling** | Vite `5.4.1`, `@vitejs/plugin-react`, ESLint `9.9.0` | Fast HMR dev server (`--host`), TypeScript checking (`tsc -b`), custom Vite transform plugins, production bundling |
| **3D Rendering (Hero)** | Three.js `0.168.0`, `three-stdlib` `2.33.0` | `WebGLRenderer`, `GLTFLoader`, `DRACOLoader`, `RGBELoader`, `AnimationMixer`, skeletal bone manipulation |
| **3D Physics (TechStack)** | `@react-three/fiber`, `@react-three/drei`, `@react-three/rapier`, `@react-three/postprocessing` | Declarative R3F `<Canvas>`, Rapier WASM rigid-body collisions, `Environment` IBL, `N8AO` ambient occlusion |
| **Animations & Scrolling** | GSAP `3.12.7`, `gsap-trial` (`ScrollSmoother`, `SplitText`), `@gsap/react` | Smooth inertial scrolling, scroll-scrubbed 3D timelines, character/word text splitting |
| **UI & Analytics** | `react-icons`, `react-fast-marquee`, `@vercel/analytics` | Vector icons, preloader marquee banner, production analytics |

---

## Project File Structure

```text
myportfolio/
├── index.html                          # Root HTML entry point, SEO title & meta tags
├── package.json                        # Scripts (dev, build, lint, preview) and dependencies
├── vite.config.ts                      # Vite config + neutralizeGsapTrial() build plugin
├── tsconfig.json / tsconfig.app.json   # TypeScript compiler configuration
├── public/                             # Static assets served directly from root URL "/"
│   ├── Dev_Gangwar_Resume.pdf          # Downloadable resume opened from SocialIcons
│   ├── draco/                          # Google Draco WASM mesh decompression decoder
│   │   ├── draco_decoder.js
│   │   └── draco_decoder.wasm
│   ├── images/                         # Project screenshots & tech stack sphere textures
│   └── models/
│       ├── character.glb               # Draco-compressed 3D character, desk, monitor & animations
│       └── char_enviorment.hdr         # Equirectangular HDRI map for reflections & IBL lighting
└── src/
    ├── main.tsx                        # React mount + gsap.config({ trialWarn: false })
    ├── App.tsx                         # Lazy-loads MainContainer & CharacterModel inside LoadingProvider
    ├── index.css                       # Global theme variables, fonts, scrollbar hiding
    ├── data/
    │   └── boneData.ts                 # Filtered skeleton bone lists (typingBoneNames, eyebrowBoneNames)
    ├── context/
    │   └── LoadingProvider.tsx         # Global loading state (isLoading, loading %) + Preloader render
    └── components/
        ├── MainContainer.tsx           # Layout shell: Cursor, Navbar, SocialIcons, 3D Character & sections
        ├── Loading.tsx                 # Marquee preloader UI & setProgress() percentage controller
        ├── Navbar.tsx                  # Header nav links + GSAP ScrollSmoother initialization
        ├── HoverLinks.tsx              # Dual-layer vertical roll hover animation component
        ├── Landing.tsx                 # Hero section ("DEV GANGWAR", animated Developer/Engineer title)
        ├── About.tsx                   # Summary of Full Stack Java/Spring Boot/React background
        ├── WhatIDo.tsx                 # Backend & Frontend interactive skill cards (hover / mobile click)
        ├── Career.tsx                  # Animated career & education timeline (Internship, B.Tech, School)
        ├── Work.tsx & WorkImage.tsx    # Swipeable 4-project carousel with optional video hover preview
        ├── TechStack.tsx               # R3F + Rapier 3D zero-gravity physics spheres section
        ├── Contact.tsx                 # Email, phone, social links & footer
        ├── SocialIcons.tsx             # Fixed social sidebar + magnetic hover + Resume link
        ├── Cursor.tsx                  # Custom 2D canvas shooting-star trail + star cursor head
        ├── Character/
        │   ├── index.tsx               # Character wrapper rendering <Scene />
        │   ├── Scene.tsx               # WebGL setup, camera, IntersectionObserver pause, render loop
        │   └── utils/
        │       ├── character.ts        # Loads character.glb, applies materials, sets GSAP timelines
        │       ├── lighting.ts         # HDR environment, directional/key/ambient/screen point lights
        │       ├── animationUtils.ts   # Track-filtered skeletal animations (intro, typing, blink, browup)
        │       ├── mouseUtils.ts       # Normalizes cursor/touch and lerps head bone rotation (spine006)
        │       └── resizeUtils.ts      # Responsive camera zoom/position & ScrollTrigger rebuild on resize
        ├── utils/
        │   ├── initialFX.ts            # Post-load hero SplitText reveals & Developer/Engineer loop
        │   ├── GsapScroll.ts           # ScrollTrigger timelines (tl1, tl2, tl3, careerTimeline)
        │   └── splitText.ts            # Scroll-triggered word/character reveals for .para and .title
        └── styles/                     # Scoped component CSS stylesheets
```

---

## Public Assets & Resources

All files in `public/` are bundled statically without hashing so loaders can fetch them via deterministic paths:

- **`/models/character.glb` (~1.5 MB)**: Contains the 3D developer rig, workstation desk, keyboard, monitor (`Plane004`), glowing screen mesh (`screenlight`), and baked animation clips (`introAnimation`, `typing`, `Blink`, `browup`, `key1`, `key2`, `key5`, `key6`).
- **`/draco/draco_decoder.js` & `draco_decoder.wasm`**: WebAssembly decoder used by `DRACOLoader` to decompress geometry inside `character.glb` on a background thread.
- **`/models/char_enviorment.hdr` (~295 KB)**: Loaded via `RGBELoader` in `lighting.ts` and `<Environment>` in `TechStack.tsx` for realistic physically based reflections.
- **`/images/*`**:
  - *Project Previews*: `bookloop.png`, `royalspice.png`, `rpsgame.png`, `placeholder.webp`.
  - *3D Sphere Textures*: `javaimg.png`, `springboot.png`, `redis.png`, `spring.png`, `docker.png`, `github.png`, `junit.png`, `postgresql.png`, `react2.webp`, `next2.webp`, `hibernate.png`, `mongo.webp`, `mysql.webp`, `typescript.webp`, `javascript.webp`.
- **`/Dev_Gangwar_Resume.pdf`**: Served directly when clicking the Resume button.

---

## End-to-End Application Workflow

```mermaid
flowchart TD
    A["index.html -> main.tsx -> App.tsx"] --> B["LoadingProvider renders Loading % screen"]
    A --> C["React.lazy loads MainContainer & CharacterModel"]
    C --> D["Scene.tsx creates WebGLRenderer & PerspectiveCamera"]
    D --> E["character.ts fetches /models/character.glb via DRACOLoader"]
    E --> F["Compile shaders (compileAsync), apply materials, init AnimationMixer"]
    F --> G["setCharTimeline() & setAllTimeline() attach GSAP ScrollTriggers"]
    F --> H["progress.loaded() hits 100% -> initialFX() runs"]
    H --> I["ScrollSmoother unpaused, lights fade in, introAnimation plays"]
    I --> J["User Scrolls Down Page"]
    J --> K["tl1 -> tl2 -> tl3 move 3D character, camera & monitor"]
    J --> L["IntersectionObserver pauses Character offscreen & starts TechStack Rapier Physics"]
```

### Step-by-Step Execution Flow

1. **Initialization (`main.tsx` → `App.tsx`)**: Disables GSAP trial warnings, mounts `<LoadingProvider>`, and lazy-loads `MainContainer` and `CharacterModel`. Scrolling remains locked (`smoother.paused(true)`) while assets load.
2. **3D Asset Loading (`Scene.tsx` → `character.ts`)**: `GLTFLoader` + `DRACOLoader` loads `/models/character.glb`, compiles materials asynchronously (`renderer.compileAsync`), assigns custom `MeshStandardMaterial` surfaces by mesh name, and registers scroll timelines.
3. **Reveal (`Loading.tsx` → `initialFX.ts`)**: Once loading reaches `100%`, `Loading.tsx` dynamically imports `initialFX.ts`, unpauses `ScrollSmoother`, fades in the scene lights (`turnOnLights()`), plays `introAnimation` + `Blink`, splits hero text into characters, and starts the sequential `"Developer"` ↔ `"Engineer"` loop.
4. **Interactive Scroll & Exit (`GsapScroll.ts`)**:
   - `tl1` (Landing → About): Rotates character, zooms camera, shifts model left on desktop or dims opacity (`0.15`) on mobile for text legibility.
   - `tl2` (About → What I Do): Zooms out, tilts neck bone (`spine005`), reveals monitor & flickering `screenlight`, and slides in the skill cards.
   - `tl3` (What I Do → Lower Sections): Translates `.character-model` off-screen (`y: "-100%"`), after which `IntersectionObserver` pauses the Character WebGL loop completely.
5. **Physics Activation (`TechStack.tsx`)**: As the user scrolls near `#techstack`, `IntersectionObserver` switches `<Canvas frameloop>` from `"never"` to `"always"`, running Rapier 3D sphere attraction and cursor repulsion.

---

## 3D Character & Animation Pipeline

- **Skeletal Track Filtering (`animationUtils.ts` + `boneData.ts`)**: Normally, playing a full-body animation clip overrides all bones (including the head). To allow independent mouse head tracking while the character types, `filterAnimationTracks()` filters the `typing` clip down to only the arm, hand, finger, and leg bones listed in `typingBoneNames`, leaving the head bone (`spine006`) free for real-time cursor interpolation.
- **Smooth Head Tracking (`mouseUtils.ts`)**: Mouse and touch coordinates are normalized to `[-1, 1]` and clamped within `Math.PI / 6`, then smoothly applied every frame using `THREE.MathUtils.lerp`.
- **Responsive Camera Framing (`Scene.tsx` & `resizeUtils.ts`)**:
  - Desktop (`> 1024px`): Camera at `(0, 13.1, 24.7)` with `zoom: 1.1`.
  - Tablet/Mobile (`<= 1024px`): Camera pulled back to `(0, 11.2, 29.5)` with `zoom: 0.92` so the character's head, keyboard, and desk stay properly framed.

---

## Physics Tech Stack Section

- **Zero-Gravity Attraction (`TechStack.tsx`)**: Uses `<Physics gravity={[0, 0, 0]}>` with 30 `<RigidBody>` spheres (`BallCollider` + `CylinderCollider` for realistic rolling/bumping).
- **Frame Loop Mechanics**: Every `useFrame` tick, each sphere computes a normalized vector toward the origin and applies an impulse scaled by `delta`, pulling spheres together into a floating cluster.
- **Interactive Pointer Collider**: A kinematic `<Pointer>` body mirrors the user's cursor in 3D viewport coordinates, scattering spheres on contact.

---

## Performance Optimizations & Engineering Fixes

Key production engineering improvements implemented in this repository:

1. **Off-Screen WebGL Auto-Pause (`Scene.tsx`)**: Added an `IntersectionObserver` (`rootMargin: "120px 0px 120px 0px"`) on the character container so the WebGL render loop stops completely once the character scrolls off-screen, freeing GPU resources for the Work and TechStack sections.
2. **Shadow Pass Reduction (`lighting.ts`)**: Disabled `pointLight.castShadow` (eliminating 6 cube-map shadow passes per frame) and tuned directional shadow map sizes (`512x512` on `<= 1024px`, `1024x1024` on desktop).
3. **2D Canvas Cursor Optimization (`Cursor.tsx`, `Cursor.css`)**: Replaced per-segment `ctx.shadowBlur` calls (which caused CPU/GPU Gaussian blur stalls during fast mouse movement) with lightweight layered translucent strokes, paused the canvas `requestAnimationFrame` loop when idle, and replaced React `useState` updates with direct DOM `classList` toggles.
4. **R3F & Rapier Memory/Shader Tuning (`TechStack.tsx`)**: Capped `<Canvas dpr>` (`[1, 1.5]` desktop / `[1, 1.25]` mobile), configured `N8AO` with `halfRes` and `quality="performance"` (disabled on mobile), stabilized sphere materials via `useMemo`, and reused pre-allocated `THREE.Vector3` instances inside `useFrame` to eliminate garbage-collection micro-stutters.
5. **GPU-Composited CSS & Smooth Scroll Alignment (`index.css`, `Navbar.tsx`, `GsapScroll.ts`, `Career.css`, `Landing.css`, `SocialIcons.tsx`)**: Removed conflicting native CSS `scroll-behavior: smooth`, tuned `ScrollSmoother` + `scrub: 0.5`, converted animated `box-shadow` / `filter: blur(...)` layers to GPU-composited radial gradients and transforms, and changed `SocialIcons` from 4 permanent rAF loops to self-stopping hover-triggered loops.
6. **Production Deployment & Network Fixes (`character.ts`, `vite.config.ts`, `Landing.tsx`, `initialFX.ts`)**:
   - Served unencrypted `/models/character.glb` directly so loading never fails with `crypto.subtle` errors over non-HTTPS LAN testing (`http://192.168.x.x`).
   - Untracked `.glb` from Git LFS (`.gitattributes` removal) so cloud hosts clone the real 1.5 MB binary instead of a 132-byte Git LFS text pointer.
   - Added a Vite pre-transform plugin (`neutralizeGsapTrial`) and `initialFX` sequential timeline fixes to ensure clean production builds without overlapping hero headings or domain redirects.

---

## Featured Projects Showcased

1. **BookLoop** — *Online Book Marketplace* (`Next.js, Spring Boot, PostgreSQL, Spring Security, JWT, Google OAuth 2.0, WebSocket, STOMP`)
2. **Royal Spice** — *Restaurant Booking & Management Platform* (`React.js, Spring Boot, Spring Security, JPA/Hibernate, PostgreSQL, REST APIs, Redis, Gmail SMTP`)
3. **RPS Arena** — *Full Stack Web Game* (`Next.js, React, TypeScript, Java, Spring Boot, PostgreSQL, REST APIs, Tailwind CSS`)
4. **iNexarum Web App** — *Full Stack Internship Platform* (`Java, Spring Boot, React.js, PostgreSQL, REST APIs, Git, Agile`)

---

## Local Development & Build Commands

```bash
# 1. Install dependencies
npm install

# 2. Start development server (accessible on localhost and local Wi-Fi network)
npm run dev

# 3. Type-check and build production bundle into dist/
npm run build

# 4. Preview production build locally
npm run preview

# 5. Run ESLint
npm run lint
```

---

## Contact & Links

- **Developer**: Dev Gangwar
- **Email**: [devg91055@gmail.com](mailto:devg91055@gmail.com)
- **GitHub**: [https://github.com/Devgangwar1206](https://github.com/Devgangwar1206)
- **LinkedIn**: [https://www.linkedin.com/in/dev-gangwar](https://www.linkedin.com/in/dev-gangwar)
- **X (Twitter)**: [https://x.com/Devgangwar8gun](https://x.com/Devgangwar8gun)

---

## Credits & Attribution

Base portfolio layout and 3D scene inspiration adapted from **Moncy Yohannan**, customized and engineered with personal Java Full Stack projects, career history, responsive mobile/tablet UX, production deployment fixes, and 60fps performance optimizations by **Dev Gangwar**. See `LICENSE` for license terms.
