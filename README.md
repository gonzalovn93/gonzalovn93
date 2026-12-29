# Hi, I'm Gonza 👋

📍 San Francisco, CA &nbsp;|&nbsp; 💼 PM at Google &nbsp;|&nbsp; 🎓 Haas MBA '26 &nbsp;|&nbsp; ⚡ Ex-Intuit, Rappi &nbsp;|&nbsp; 🌎 Lima → Silicon Valley

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=flat&logo=notion&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white)

> Systems thinker. Hands-on builder. AI-native PM.  
> I build products and the systems I need to ship them faster.  
> 9+ years across consumer tech, ads, fintech, and B2B platforms.

---

## 🚀 Recent Builds (Dec 2026)

### 🥊 [DOOMSDAY COLLISION: MARVEL vs. DC](https://github.com/gonzalovn93/doomsday-collision) · [Play Live ↗](https://gonzalovn93.github.io/doomsday-collision/)

<a href="https://gonzalovn93.github.io/doomsday-collision/">
  <img src="https://raw.githubusercontent.com/gonzalovn93/doomsday-collision/main/docs/showcase/combat-2v2.png" alt="DOOMSDAY COLLISION 2v2 Tag-Team Assist Gameplay" width="760" />
</a>

**60 FPS 2D comic-ink arcade fighting game & 4-stage interactive dev studio** inspired by *Marvel vs. Capcom 2* and *Guilty Gear Strive*, built in React 19, TypeScript, HTML5 Canvas 2D, and procedural Web Audio (zero external audio/sprite files).
- **32-Fighter Roster (16 Marvel vs. 16 DC across Waves 1–3):** Custom procedural cel-ink rigs, 4-swatch token palettes, and signature archetype mechanics — 1-Hit Super Armor heavyweights (Hulk, Doomsday, Bane, Thor, Venom), translucent phase/teleport counters (Nightcrawler BAMF VFX, Vision, Scarlet Witch, Martian Manhunter, Zatanna), `0.00px` muzzle-locked beams (Cyclops, Vision, Iron Man), and bespoke weapon constructs.
- **Full Arcade Feature Set:** 1v1 Solo Clash & 2v2 Tag-Team Assist/Swap with recoverable Red Health, 4 five-layer parallax arenas, Arcade Ladder with final boss fight, 3-tier VS. CPU AI, Local 2P (keyboard + W3C Gamepad API), Training Mode with live Startup/Active/Recovery frame-data HUD and hitbox viewer, and a touch pad for Surface/tablets.
- **Combat System & 4-Stage Studio Suite:** 5-tier cancelable attack chain (`Z → X → C → A/S/D → Space`), adaptive arrow-key `ASD/ZXC` left-hand arcade cluster, synthesized Web Audio SFX + 4 stage synth-rock BGM tracks, plus a toggleable Studio Suite (Character Bible, Storyboard & Stages, Motion & Juice Lab) verified by headless Playwright 60 FPS suites.

### ✨ [Recap 2026 · Plan 2027](https://github.com/gonzalovn93/plan-2027) · [Open App ↗](https://gonzalovn93.github.io/plan-2027/)

<a href="https://gonzalovn93.github.io/plan-2027/">
  <img src="https://raw.githubusercontent.com/gonzalovn93/plan-2027/main/docs/showcase/recap-2026.png" alt="Recap 2026 Plan 2027 Editorial Couple Planner" width="760" />
</a>

**Editorial year-end retrospective & 2027 couple planning app** built as a shareable zero-account web template with real-time local Wi-Fi multiplayer sync.
- **5 Guided Experiences:** Wax-sealed welcome envelope with customizable couple names, **Recap 2026** (year awards, monthly timeline, reflections), **Metas 2027** (6 categories including *Social & Amigos*, priorities, quarters, owners, first steps), **Viajes 2027** (trip planner with budgets, dates, and monthly anchors), **Deseos** (interactive star jar), and **Ruleta & Trivia** (Canvas-rendered spin wheel with custom decks + couple trivia session).
- **Local-First LWW-CRDT Wi-Fi Sync:** Run `npm run dev:wifi` to edit concurrently from laptop and phones on the same LAN with zero cloud accounts — powered by a custom Vite middleware (`vite-lan-sync.mjs`), append-safe Last-Write-Wins CRDT merge with tombstones (`crdtMerge.ts`), Server-Sent Events (SSE), single-flight retry queue, and atomic `.json` + `.bak` disk persistence.
- **Craft & Portability:** Reading vs. Editing modes (`Ctrl/Cmd + E`), procedural Web Audio fireplace & holiday chimes (`holidayAudio.ts`), Canvas snow/bokeh engine (`snowCanvas.ts`), **Keepsake Studio** (aesthetic Canvas PNG share cards + printable editorial PDF), and 1-click export to Notion/Markdown (`.md`) or full `.json` backup.

### 🗺️ [Bienvenidos a San Francisco · Familia 2026/27](https://github.com/gonzalovn93/sf-familia-2026) · [Open App ↗](https://gonzalovn93.github.io/sf-familia-2026/)

<a href="https://gonzalovn93.github.io/sf-familia-2026/">
  <img src="https://raw.githubusercontent.com/gonzalovn93/sf-familia-2026/main/docs/showcase/mapa-interactivo.png" alt="Bienvenidos a San Francisco Hand-Crafted SVG Bay Area Map" width="760" />
</a>

**Offline-first family travel companion PWA** designed for a 16-day San Francisco Christmas & New Year trip across 6 family members (two visiting couples + hosts).
- **Hand-Crafted Interactive Bay Area Map:** Custom SVG map with touch pinch-zoom, drag, mouse-wheel, and keyboard navigation, day-by-day strip (Dec 26 → Jan 10), animated dashed routes, bouncing numbered pins, animated vehicle tour (*Recorrer el viaje*), and direct Google Maps links.
- **Live Sync Across 6 Phones (Offline-First):** Powered by Supabase PostgREST + Realtime WebSocket with optimistic `localStorage` state and an offline mutation queue (`familySync.tsx`) — synchronizes 12 illustrated **Pasaporte SF** confetti stamps across everyone plus independent packing checklists per couple.
- **Thoughtful UX for Parents:** Personalized Dec 25 arrival welcome banners by couple (`?pareja=`), WhatsApp & scannable QR sharing, large-text accessibility toggle (`A / A+`), installable PWA with service worker & OG preview card, and automated Vitest + multi-viewport Playwright E2E tests.

---

## 🔧 Earlier Builds & Systems

I run my life on systems — Notion databases, AI agent workflows, and custom tools. If a workflow exists, I've probably turned it into a product.

- ⚙️ [**ai-operating-system**](https://github.com/gonzalovn93/ai-operating-system) — Curated architecture of 54+ AI-native workflows across product, content, and personal productivity.
- 🎬 [**WhatIfStudios**](https://github.com/gonzalovn93/whatifstudios) — Automated AI video pipeline that generates cinematic "what if" matchup videos from research & script to voice, video, and YouTube publish (~$1.43/video).
- 🧠 [**model-stack**](https://github.com/gonzalovn93/model-stack) — Decision framework, best-model-per-task registry, and codebase scanner to catch stale or deprecated AI model IDs.
- 🎓 [**ai-study-hub**](https://github.com/gonzalovn93/ai-study-hub) — Interactive study companion for the Berkeley Haas Business AI curriculum (Map / Learn / Quiz / Ask).
- 🏀 **GoPlai** *(2025–2026, archived)* — Built computer vision + LLM highlight generation for amateur athletes; 150+ user interviews, MVP shipped in 3 months, top 10% YC.

---

## 📈 Background

- **Google** — Product Manager on Search
- **Berkeley Haas** — FTMBA '26 · Tech Club Co-President · Berkeley Leader & P&Q Best & Brightest 2026 · Dean's Speaker Series interviewer (Aravind Srinivas, CEO Perplexity)
- **Intuit** — Shipped first vendor-powered onboarding prefill MVP in 8 weeks, $19M modeled impact
- **Rappi** — Built RappiAds from 0→1, scaled to $6M/month revenue across 9 LatAm markets
- **Alicorp** — Launched two B2B platforms (IoT + ML), $10M+ enterprise value
- **NXTEP** — Founded Peru's first product & growth community, 600+ members

---

## ✍️ Writing

I share product thinking, AI workflows, and builder lessons with 15.9K+ followers on LinkedIn.

→ [linkedin.com/in/gonzalov93](https://linkedin.com/in/gonzalov93)  
→ [gonzavasquez.vercel.app](https://gonzavasquez.vercel.app/)

---

*The opinions and side projects stated here are my own, not those of my company.*
