# Master Portfolio Handoff (`PORTFOLIO-HANDOFF.md`)

**Project:** Suhana Shrestha — Personal Portfolio  
**Owner:** Suhana Shrestha (Third-Year UX Design Student & Freelance Graphic Designer)  
**Workflow:** Markdown Documentation → GitHub Repository → Claude (Prompt Generation) → **Antigravity** (Build & Implementation)

---

## 1. How to Use This Handoff
This document is the **single master index** connecting all portfolio documentation. When generating build prompts in Claude for **Antigravity**, always enforce the rules below and reference the specific companion file for deep detail.

### Companion File Map
| File | Purpose |
| :--- | :--- |
| `heatbureau.com-DESIGN.md` | Visual design system baseline (dark charcoal ground, typography, high-contrast restraint) |
| `INTERACTIONS.md` | Verified desktop & mobile reversible scroll-scrubbed hero animations + `prefers-reduced-motion` fallback |
| `LAYOUT.md` | Full route architecture (`/`, `/projects`, `/projects/[slug]`, `/services`, `/about`) & responsive rules |
| `REFERENCE-ANALYSIS.md` | What to keep, adapt, and reject from `heatbureau.com` |
| `ABOUT.md` | Positioning, industry sectors, 80k+ view Reel result, education, toolkit |
| `PROJECTS.md` | Full inventory of flagship case studies, personal merchandise, and sub-archives |
| `SERVICES.md` | Freelance offerings, custom-quote model, inquiry flow, and scope boundaries |

---

## 2. Core Non-Negotiables (Enforce in Every Antigravity Prompt)

1. **Equal-Weight UX/UI + Graphic Balance**
   - Main `/projects` archive leads with flagship case studies (*Zariya*, *SWA*, anonymized client branding/collateral, *12-Dog Number Illustration Series* merchandise).
   - **Social Media Reels** (`/projects/social-media`) and **Posters** (`/projects/posters`) live as **individual entries inside dedicated sub-archives** linked from `/projects` so high graphic volume never drowns out UX depth.

2. **Aspect-Ratio Preservation**
   - Never force `9:16` vertical Reels or portrait posters into landscape `16:9` containers. Use native-ratio containers across archives.

3. **Verified Scroll Interaction & Reversibility**
   - **Desktop:** Reversible, 1:1 scroll-scrubbed center-anchored nested zoom-through hero leading to the `PROJECTS` entry and footer. Minimal monochrome tile bursts allowed before takeover.
   - **Mobile:** Preserve portrait-proportioned nested zoom-through and touch reversibility; drop heavy early tile clutter.
   - **Accessibility:** Provide a calm static or simple cross-fade fallback for `prefers-reduced-motion: reduce`.

4. **Privacy & Anonymization**
   - **Do NOT display client names publicly.** Reference client work strictly by industry/sector (e.g., *Sports & Fitness Brand*, *F&B / Hospitality Client*, *Kitchen Appliance Client*, *Travel & Hospitality Brand*).
   - Academic projects (*Zariya*, *SWA*) and personal merchandise (*12-Dog Number Illustration Series*) may be named publicly.

5. **Pricing, Scope & Conversion**
   - All freelance services operate on a **Request a Custom Quote** basis with **private pricing**.
   - Primary inquiry channels: **Call, WhatsApp, and Email**.
   - **Included capabilities:** UI/UX Design, Website Market Research, Creative Direction, Social Media Handling (posts, shooting, editing Reels), Brand Identity, Company Profiles, Brochures, and **Backend Development**.
   - **Explicit exclusions:** **Printing logistics** and **Paid ad management**.

---

## 3. Suggested Build Sequence (Claude → Antigravity Prompts)
Generate prompts in this order so layout and interactions stay solid from the start:

1. **Foundation & Design Tokens** — Dark ground, typography scale, persistent top nav (desktop horizontal / mobile hamburger), and responsive footer (4-col desktop / 2×2 mobile).
2. **Hero Scroll-Scrub Timeline (`/`)** — Reversible nested zoom-through on desktop & mobile with `prefers-reduced-motion` fallback.
3. **Projects Archive (`/projects`) & Sub-Archives** — Main flagship showcase + dedicated `/projects/social-media` (`9:16`/`1:1`) and `/projects/posters` (portrait) sub-archives.
4. **Case Study Template (`/projects/[slug]`)** — 4-column metadata strip (`project`, `bio`, `deliverables`, `year`), full-bleed/editorial visual stack, and `Related projects` strip.
5. **Services (`/services`) & About (`/about`)** — Numbered editorial problem blocks, expandable service accordions, custom-quote CTAs, and Suhana's positioning/sectors/background.
6. **QA & Polish** — Verify mobile touch scroll reversal, aspect ratios, anonymized copy check, and live Call/WhatsApp/Email links.

---

## 4. Open Pre-Launch Checklist
- [ ] Add final public contact details (Email, WhatsApp, Phone, LinkedIn/Instagram/Behance) to `ABOUT.md`, `SERVICES.md`, and footer.
- [ ] Export high-resolution masters for nested hero frames (desktop & portrait mobile crops).
- [ ] Confirm exact years for *Zariya* and the *Travel & Hospitality Brand* stationery project.
- [ ] Add final exports & merch mockups for the *12-Dog Number Illustration Series*.