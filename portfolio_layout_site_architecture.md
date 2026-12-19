# Portfolio Layout & Site Architecture (`LAYOUT.md`)

This document maps the verified site architecture of `heatbureau.com` (from the full desktop site-flow recording and mobile hero recording) onto **Suhana Shrestha's Personal Portfolio**, tailored to balance **UX/UI Design** and **Graphic Design** equally.

> **Companion files:** Use alongside `heatbureau.com-DESIGN.md` (visual tokens/typography) and `INTERACTIONS.md` (desktop & mobile scroll/hero mechanics).

---

## 1. Site Map & Navigation Flow

### Primary Navigation (Persistent Top Bar)
- **Desktop:** Minimal horizontal bar — Brand mark left (`SUHANA SHRESTHA` / personal wordmark), centered links (`PROJECTS`, `SERVICES`, `ABOUT`), year/availability right (`© 2026`).
- **Mobile:** Simplified two-item bar — Brand mark left, hamburger menu toggle (`=`) right.
- **Navigation principle:** Clicking the brand mark always returns to `/` (Home Hero). Every page ends with the persistent multi-column footer.

### Routes / Pages
1. **`/` — Home (Hero Experience)**
2. **`/projects` — Projects Archive (Curated + Individual Archives)**
3. **`/projects/[slug]` — Case Study / Archive Detail View**
4. **`/services` — Freelance Services**
5. **`/about` — About / Studio & Philosophy**

---

## 2. Page-by-Page Layout Blueprint

### 2.1 Home (`/`) — Experience-First Hero
*Adapted directly from Heat Bureau's desktop & mobile hero flow.*
- **Initial State (0% scroll):** Dark editorial canvas, centered personal wordmark/logo, subtle tagline at bottom (`GRAPHIC DESIGN · UI/UX DESIGN`).
- **Pre-takeover (Desktop only):** Monochrome editorial image tiles flash briefly around the wordmark; mobile skips heavy tile clutter.
- **Core Scroll-Through Sequence:** Reversible, center-anchored nested zoom-through showcasing a tight curated mix of Suhana's signature graphic compositions and UX/UI screens.
- **Exit / Handoff:** Final frame settles with a centered `PROJECTS` entry trigger (leading to `/projects`) above the persistent footer.

### 2.2 Projects Archive (`/projects`)
*Balances UX/UI depth with individual Graphic Design, Social Media Reels, and Posters archives.*
- **Header Band:** Large display title (`projects`) left; short intro + discipline count right (with clear filter/anchor links: `All`, `UI/UX`, `Brand & Identity`, `Posters`, `Social Media Reels`).
- **Archive Structure (Individual Entries Kept Separate):**
  1. **Flagship UI/UX Case Studies**
     - *SWA* — Website UI/UX Concept (Academic, 2025)
     - *Zariya* — Community Donation Mobile App (Academic Team of 3, 6 months)
  2. **Brand Identity & Logos**
     - *SWA* — Visual Identity & Logo (Academic, 2025)
     - *Sports Kraft* — Logo Design (Client, 2025)
     - *Dream Escapes* — Stationery & Mockups (Business cards, letterhead, pins)
  3. **Posters (Individual Archive)**
     - Dedicated editorial archive grid preserving print/portrait aspect ratios: Badminton Tournament, *LeBron James*, *Porsche*, *Rust*, and sports/event graphics.
  4. **Social Media Design & Reels (Individual Archive)**
     - Dedicated vertical (`9:16`) and square (`1:1`) media grid preserving native proportions without forced cropping: *Dyson*, *Jalebi Rabdi* / sweets & gifting hampers, ceramic cup set, *The Platter*, *Mala Stuff*, and swatch/diamond visuals.
- **Card Grammar:** Clean image container (matched to natural aspect ratio where needed) + project title left + discipline tag (`UI/UX DESIGN`, `VISUAL IDENTITY`, `POSTER`, `SOCIAL REEL`) right.

### 2.3 Case Study / Project Detail (`/projects/[slug]`)
*Adapted from Heat Bureau's `Uilliam's` and `One of One` templates.*
- **Top Metadata Strip (4-column desktop / 2×2 mobile):**
  - `project` (title)
  - `bio` / `overview` (short problem/context sentence)
  - `deliverables` (e.g., UX Research, UI Design, Prototyping, Visual Identity, Poster)
  - `year` (e.g., `2025`, `2026`)
- **Visual & Narrative Stack:**
  - *For UI/UX projects (`SWA`, `Zariya`):* Full-bleed hero UI frame → concise problem/constraints/research callouts → user flow & wireframes → final high-fidelity screens & interactive prototype links.
  - *For Graphic / Identity / Posters / Reels:* Full-bleed and editorial split visuals showcasing typography, packaging, mockups, or playable 9:16 Reels with short design-rationale notes.
- **Bottom Navigation:** `Related projects` 2-card strip → persistent footer.

### 2.4 Services (`/services`)
*Adapted from Heat Bureau's `/services` accordion layout.*
- **Section 1 — Problems I Solve:** Numbered editorial list (`01`–`04`) speaking directly to freelance clients needing brand visuals or UX/UI improvements.
- **Section 2 — Who I Work With:** Short split header (`Who It's For`) with concise client types (startups, small brands, creators, agencies needing UX or graphic support).
- **Section 3 — Freelance Services (Expandable Accordion Rows):**
  - `01. UI/UX Design` (Wireframing, App & Web UI, Prototyping, UX Audits)
  - `02. Brand & Visual Identity` (Logos, Visual Systems, Packaging, Stationery)
  - `03. Social Media & Campaign Graphics` (Posters, Carousels, Vertical Reels, Launch Visuals)

### 2.5 About (`/about`)
*Adapted from Heat Bureau's `/about` editorial manifesto layout.*
- **Lead Statement:** Large editorial headline capturing Suhana's dual discipline (2nd-year UX student + freelance graphic designer).
- **Numbered Philosophy Columns (`01` / `02`):** Design approach blending user-centred thinking with experimental visual craft.
- **Background & Experience Strip:**
  - Education: Bachelor of UX Design — MIT World Peace University (`2024–2028`).
  - Experience: Freelance Designer (`2026`), Brandboost, Bluebell Agro Cart, Design XPO.
  - Tools: Figma, Framer, Adobe Photoshop, Adobe Illustrator, Canva.
- **Closing Contact Block:** `[ Contacts ]` lead-in CTA (`Email` / `LinkedIn`) flowing directly into the footer.

### 2.6 Persistent Footer
- **Desktop:** 4-column horizontal layout:
  - `[index]` (`PROJECTS`, `SERVICES`, `ABOUT`)
  - `[social]` (`LINKEDIN`, `BEHANCE`, `INSTAGRAM`)
  - `[reach]` (`EMAIL`, optional phone/booking link)
  - `[location]` (Current base / remote availability)
- **Mobile:** Compact **2×2 grid** matching the desktop groups, with legal/copyright stacked underneath.

---

## 3. Responsive Layout Rules
- **Aspect-ratio preservation:** Never force `9:16` Reels or portrait posters into landscape `16:9` frames; use dedicated archive rows so UX screens, square posts, and vertical media all breathe naturally.
- **Navigation & readability:** Keep sticky top chrome minimal so scroll-driven hero moments never compete with dense UI bars.
- **Client conversion:** Ensure `PROJECTS` and `EMAIL` are always one tap/click away from any page.

---

## 4. Next Steps & Companion Docs to Complete
- `REFERENCE-ANALYSIS.md` — What to adapt vs. keep vs. avoid from Heat Bureau.
- `ABOUT.md` — Final bio copy, public contact details, and tone of voice.
- `PROJECTS.md` — Full case-study copy and asset checklist for *SWA*, *Zariya*, *Sports Kraft*, *Dream Escapes*, Posters, and Social Media Reels.
- `SERVICES.md` — Final freelance service descriptions and pricing/inquiry flow.
- `PORTFOLIO-HANDOFF.md` — Consolidated brief for GitHub & Antigravity.