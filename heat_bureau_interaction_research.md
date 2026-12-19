# Heat Bureau — Interaction Research (`INTERACTIONS.md`)

This document captures the verified scroll and hero interaction mechanics from three screen recordings of `heatbureau.com`:

* **Desktop (Forward):** `Screen Recording 2026-12-19 at 1.08.59 PM.mov` (~24.8s)
* **Desktop (Reverse):** `Screen Recording 2026-12-19 at 1.12.03 PM.mov` (~23.0s)
* **Mobile (Forward & Reverse):** `ScreenRecording_12-19-2026 13-13-45_1.mp4` (~15.1s)

> **Note for AI / Development Context:** Desktop and mobile interactions are intentionally separated below. When designing or coding for this portfolio, apply the **Desktop Website** section rules to wide/pointer viewports and the **Mobile Phone** section rules to narrow/touch viewports.

## PART 1: DESKTOP WEBSITE (`heatbureau.com` — Wide / Pointer Viewports)

### 1.1 Persistent Chrome & Initial State
* **Background:** Dark charcoal ground (`#1a1a1a` range; exact hex in `heatbureau.com-DESIGN.md`).
* **Top Navigation Bar:** Fixed horizontal row across the top — brand wordmark left (`HEAT® BUREAU`), nav links centered (`PROJECTS`, `SERVICES`, `STUDIO`), year/info right (`© 2025-2026`).
* **Hero Focal Point:** Centered script wordmark (`heat®`) with bottom tagline (`WE ARE A FULL-SERVICE DESIGN STUDIO`).
* **Cursor:** A small circular custom dot cursor moves smoothly across the canvas during scrolling.

### 1.2 Pre-Takeover Tile Bursts (`~00:00–00:08` forward)
* Before the full-bleed scroll takeover begins, monochrome editorial square image tiles flash and shift in clusters around and across the `heat®` wordmark (lower-right, upper horizontal row, left-to-center overlap, horizontal strip, then clearing back to dark).
* Right before the scene cuts to the full-bleed hero, brief floating blue/cyan organic droplets/dots appear around the wordmark (`~00:08`).

### 1.3 Core Mechanic: Center-Anchored Nested Zoom-Through (Scroll-Scrubbed)
As the user scrolls down, each visual layer opens as a rectangular/organic frame in the center of the current scene and expands outward to become the next full-bleed backdrop:

1. **Cyan Hand & Peach:** Deep grainy blue scene with a glowing cyan hand holding an orange/red peach.
2. **Face & Tear:** A vertical/rectangular monochrome frame opens inside the peach with stacked display typography (`NINE REMEMBERS ITS ORIGIN...`, `KAILASH MOUNTAIN`).
3. **Botanical Flower:** A monochrome botanical/flower illustration emerges at center.
4. **Orange Horse:** A rectangular frame with a warm orange-tinted horse on snow opens over the flower and expands full-bleed.
5. **Fingerprints (`PROJECTS`):** Close-up monochrome fingerprints expand into view with side text (`fire walks` / `with me.`) and a centered blue `PROJECTS` folder icon.

### 1.4 Reversibility & Scrubbing (Verified from Reverse Recording)
* **1:1 Scroll-Linked Timeline:** Scrolling slowly back up from the footer **smoothly un-nests every layer in exact reverse order** without jumping or snapping:
  * `Footer` → `Fingerprints (PROJECTS)` → `Horse` → `Flower` → `Face/Tear` → `Peach/Hand` → `heat® Hero` + brief tile flashes.
* **Technical Implication:** Build this as a single pinned, scroll-progress-driven timeline (e.g., scrubbable scroll animation), **not** one-shot fade-in/intersection triggers.

### 1.5 Exit & Footer Handoff
* The fingerprint backdrop holds while a multi-column footer settles in below: `[heat]` (`PROJECTS`, `SERVICES`, `STUDIO`), `[social]` (`CONTRA`, `BEHANCE`, `INSTAGRAM`), `[reach]` (`BOOK A CALL`, `EMAIL`), `[location]` (`TBILISI, GEORGIA`), and bottom copyright/legal links.

## PART 2: MOBILE PHONE (`heatbureau.com` — Narrow / Touch Viewports)

### 2.1 Simplified Chrome & Initial State
* **Top Navigation Bar:** Collapses desktop links into a minimal two-item row — `HEAT® BUREAU` on the left, hamburger menu icon (`=`) on the right.
* **Hero Focal Point:** Centered `heat®` wordmark on dark charcoal with `WE ARE A FULL-SERVICE DESIGN STUDIO` anchored near the bottom.

### 2.2 Core Mechanic on Touch Scroll (Preserved & Reframed)
* **Portrait-Proportioned Nested Frames:** Mobile keeps the exact same signature nested expansion and **does not** downgrade to a static stack or carousel. Instead, inner frames are cropped to tall vertical/portrait proportions suited for phone screens:
  1. `heat®` hero → glowing cyan hand & peach
  2. Portrait monochrome face/tear with stacked typography emerging inside the peach
  3. Botanical flower → portrait orange horse frame
  4. Close-up monochrome fingerprints with centered blue `PROJECTS` folder icon
* **Touch Reversibility (Verified):** Swiping back up smoothly contracts every layer in exact reverse order (`Fingerprints` → `Horse` → `Face/Peach/Hand` → `heat®` hero) without snapping.

### 2.3 Key Differences from Desktop
* **No heavy tile clutter:** The early monochrome square tile bursts seen on desktop are dropped/minimized on mobile so the initial viewport stays calm and legible.
* **Droplet accents:** Brief blue/cyan floating dots still appear around the `heat®` wordmark (`~00:13`).
* **Footer Layout:** Reflows from a single wide desktop row into a compact **2×2 grid** (`[heat]`, `[social]`, `[reach]`, `[location]`) with legal links stacked underneath.

## PART 3: Open Questions & Accessibility Guardrails
* **Tile/dot trigger (Desktop):** Confirm via DevTools if the early monochrome tile flashes and droplets around `heat®` are tied to scroll delta, pointer movement, or an ambient timer.
* **Reduced Motion:** Provide a calm, static or simple cross-fade fallback when `prefers-reduced-motion: reduce` is enabled.

## PART 4: Adaptation Rules (For Suhana's Personal Portfolio)
* **Keep (the experience & mechanic):** Dark editorial grounding, persistent minimal chrome, and the **reversible, scroll-scrubbed center-anchored nested zoom-through** on both desktop and mobile.
* **Adapt (to showcase Graphic Design + UX/UI equally):**
  * Replace studio imagery with Suhana's own graphic compositions, typography posters, and UX/UI interface frames.
  * Ensure the `PROJECTS` handoff clearly directs freelance clients to both Graphic Design and UX/UI work without confusion.
* **Do not copy:** Exact Heat Bureau branding, copy (`fire walks with me`, `GIZA PLATEAU`), studio photos, or personal metadata.