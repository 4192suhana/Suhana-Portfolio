---
version: alpha
name: Heatbureau
description: |
  Heat Bureau's design system embodies a sophisticated, boutique aesthetic
  grounded in dark, minimal surfaces with strategic bursts of neon accent
  colour. The visual language prioritizes stark contrast and typographic
  clarity, creating an atmosphere of creative intensity paired with professional
  restraint. The palette moves between deep neutrals and dramatic colour
  interventions, suggesting a studio that balances analytical rigour with
  experimental flair. Navigation is sparse and typography-led; imagery dominates
  content areas, underscoring the brand's focus on visual storytelling. The
  overall impression is intentionally exclusive and intellectually confident—a
  design system built for a creative practice that knows exactly what it stands
  for.
source:
  url: "https://heatbureau.com"
  pagesAnalyzed: 6
  extractedAt: 2026-12-19
  tokensMeasured: true
colors:
  primary: "#202020"
  link: "#0000EE"
  surface-alt: "#2722AB"
  ink: "#EEEDE4"
  body: "#5C5C59"
  muted: "#535353"
  faint: "#000000"
  accent-1: "#FF5500"
  accent-2: "#FF616E"
  accent-3: "#DAFF61"
  accent-4: "#EF61FF"
  accent-5: "#61F2FF"
  accent-6: "#00FF37"
  neutral-1: "#FFFFFF"
typography:
  display-xxl:
    fontFamily: "Inter Display"
    fontSize: 96px
    fontWeight: 600
    lineHeight: 0.9
    letterSpacing: -3.84px
  display-xl:
    fontFamily: "Inter Display"
    fontSize: 51.2px
    fontWeight: 600
    lineHeight: 1
    letterSpacing: -1.02px
  heading:
    fontFamily: "Inter Display"
    fontSize: 25.6px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: -0.51px
  body-md:
    fontFamily: "Inter Display"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0px
  body-md-strong:
    fontFamily: "Inter Display"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.48px
  body-sm:
    fontFamily: "Inter Display"
    fontSize: 14.4px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0px
  body-xs:
    fontFamily: "Inter Display"
    fontSize: 12.8px
    fontWeight: 500
    lineHeight: 1.88
    letterSpacing: 0px
    textTransform: uppercase
  code-xl:
    fontFamily: "Suisse Intl Mono Regular"
    fontSize: 96px
    fontWeight: 400
    lineHeight: 0.9
    letterSpacing: -3.84px
  code-lg:
    fontFamily: "Suisse Intl Mono Regular"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.48px
  code-md:
    fontFamily: "Suisse Intl Mono Regular"
    fontSize: 12.8px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.38px
  code-sm:
    fontFamily: "Suisse Intl Mono Regular"
    fontSize: 11.2px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0px
    textTransform: uppercase
rounded:
  none: 0px
spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 20px
  xl: 24px
  xxl: 40px
  xxxl: 60px
  section: 80px
  band: 100px
elevationStrategy: color-blocking
themes:
  derived: light   # the other theme is the site's measured palette
  light:
    bg: "#F8F8FE"
    surface: "#EEEEF4"
    surfaceRaised: "#E7E7EC"
    text: "#10101C"
    textMuted: "#71717B"
    border: "#D5D5DA"
    accent: "#0000EE"
    accentFg: "#FFFFFF"
    focusRing: "#0000EE"
    elevation: shadow
  dark:
    bg: "#0F1011"
    surface: "#2722AB"
    surfaceRaised: "#3834B2"
    text: "#EEEDE4"
    textMuted: "#5C5C59"
    border: "#2A2B2A"
    accent: "#4141FF"
    accentFg: "#FFFFFF"
    focusRing: "#0000EE"
    elevation: "border+surface"
  contrastFailures:
    - "dark: muted on bg = 2.84:1 (needs 4.5:1)"
components:
  navigation:
    textColor: "{colors.faint}"
    height: 60px
    fontSize: 12px
    fontFamily: sans-serif
    fontWeight: 400
  footer:
    textColor: "{colors.faint}"
    padding: "0px 40px 0px 40px"
    fontSize: 12px
    fontFamily: sans-serif
    fontWeight: 400
    backgroundColor: "{colors.primary}"
  link:
    typography: "{typography.body-xs}"
    textColor: "{colors.muted}"
  link-2:
    typography: "{typography.body-xs}"
    textColor: "{colors.ink}"
states:
breakpoints:
  - width: 375
    containerWidth: 260
    gridColumns: 0
    navLinksVisible: 6
    menuToggleVisible: false
    headingPx: 13
    bodyPx: 12
    sectionPaddingX: 0
  - width: 768
    containerWidth: 260
    gridColumns: 0
    navLinksVisible: 3
    menuToggleVisible: false
    headingPx: 13
    bodyPx: 12
    sectionPaddingX: 0
  - width: 1024
    containerWidth: 260
    gridColumns: 0
    navLinksVisible: 3
    menuToggleVisible: false
    headingPx: 13
    bodyPx: 12
    sectionPaddingX: 0
  - width: 1280
    containerWidth: 600
    gridColumns: 0
    navLinksVisible: 6
    menuToggleVisible: false
    headingPx: 13
    bodyPx: 12
    sectionPaddingX: 0
  - width: 1440
    containerWidth: 680
    gridColumns: 0
    navLinksVisible: 6
    menuToggleVisible: false
    headingPx: 13
    bodyPx: 12
    sectionPaddingX: 0
coverage:
  statesFound: 11
  gradientsFound: 0
  rolesUnassigned: 7
  archetypesUnnamed: 0
  archetypesDetected: 0
  responsiveMeasured: true
  stylesheetsBlocked: false
  semanticRampDeclared: false
---

# Design System Inspired by Heat Bureau

## 1. Visual Theme & Atmosphere

Heat Bureau's design system embodies a sophisticated, boutique aesthetic grounded in dark, minimal surfaces with strategic bursts of neon accent colour. The visual language prioritizes stark contrast and typographic clarity, creating an atmosphere of creative intensity paired with professional restraint. The palette moves between deep neutrals and dramatic colour interventions, suggesting a studio that balances analytical rigour with experimental flair. Navigation is sparse and typography-led; imagery dominates content areas, underscoring the brand's focus on visual storytelling. The overall impression is intentionally exclusive and intellectually confident—a design system built for a creative practice that knows exactly what it stands for.

**Key Characteristics**

- Deep charcoal and near-black surfaces (`{colors.primary}` — `#202020`) as the dominant canvas
- Cream and warm neutral headings (`{colors.ink}` — `#EEEDE4`) for maximum contrast and legibility
- Neon accent colours (`{colors.accent-1}` — `#FF5500`, `{colors.accent-2}` — `#FF616E`, and others) used as decorative highlights and visual punctuation
- Minimal shadow use; depth comes from colour-blocking and surface changes rather than drop shadows
- Monospace and geometric typefaces (Suisse Intl Mono, Inter Display) establishing a technical, forward-thinking tone
- Sharp corners throughout; no rounded radii except circles
- Generous whitespace and typography-first layouts

## 2. Color Palette & Roles

### Primary & Brand

- **Primary** (`{colors.primary}` — `#202020`): Core dark surface and primary text colour; establishes the brand's dominant visual weight across page backgrounds, navigation bars, and interactive states.

### Link & Interactive

- **Link** (`{colors.link}` — `#0000EE`): Standard web blue used for inline hyperlinks; maintains accessibility and familiar link semantics.

### Accent Colors (Decorative)

Accent colours appear as visual highlights and decorative elements across project cards, banner overlays, and typographic callouts. These colours have no functional interactive role and are deployed for expressive, atmospheric purposes:

- **Accent-1** (`{colors.accent-1}` — `#FF5500`): Warm orange; often layered over hero imagery
- **Accent-2** (`{colors.accent-2}` — `#FF616E`): Hot pink; used for graphic overlays and text highlights
- **Accent-3** (`{colors.accent-3}` — `#DAFF61`): Neon lime; occasional accents on dark backgrounds
- **Accent-4** (`{colors.accent-4}` — `#EF61FF`): Magenta; decorative graphic elements
- **Accent-5** (`{colors.accent-5}` — `#61F2FF`): Cyan; supplementary visual flourishes
- **Accent-6** (`{colors.accent-6}` — `#00FF37`): Electric green; rare accent highlights

### Neutral Scale

- **Ink** (`{colors.ink}` — `#EEEDE4`): Warm off-white; primary heading and display text colour, ensuring contrast against dark backgrounds
- **Body** (`{colors.body}` — `#5C5C59`): Mid-tone grey; used for body copy and secondary text
- **Muted** (`{colors.muted}` — `#535353`): Darker grey; captions, secondary metadata, and tertiary text
- **Faint** (`{colors.faint}` — `#000000`): Pure black; used sparingly for placeholder text and ultra-high contrast situations

### Surface & Borders

- **Surface Alt** (`{colors.surface-alt}` — `#2722AB`): Deep purple-blue; employed as an alternating section band to add visual rhythm and break monotony in long-form layouts
- **Neutral** (`{colors.neutral-1}` — `#FFFFFF`): Pure white; rare use as a full-bleed surface or high-contrast accent against dark backgrounds

## 3. Typography Rules

### Font Family

**Primary:** Inter Display with fallback to `-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`

**Secondary (Monospace):** Suisse Intl Mono with fallback to `'Courier New', monospace`

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|---|---|---|---|---|---|---|
| Display XXL | Inter Display | 96px | 600 | 0.9 | -3.84px | Hero headings; maximum visual impact; tight negative tracking |
| Display XL | Inter Display | 51.2px | 600 | 1 | -1.02px | Large section headings; dramatic scale; negative tracking |
| Heading | Inter Display | 25.6px | 500 | 1.2 | -0.51px | Subsection and card titles; medium weight for balance |
| Body MD | Inter Display | 16px | 400 | 1.2 | 0px | Primary body copy; default reading text |
| Body MD Strong | Inter Display | 16px | 600 | 1.2 | -0.48px | Emphasis within body text; bolded copy |
| Body SM | Inter Display | 14.4px | 400 | 1.2 | 0px | Supplementary text; slightly reduced scale |
| Body XS | Inter Display | 12.8px | 500 | 1.88 | 0px | Uppercase labels, metadata, navigation items; tall line height for spaciousness |
| Code XL | Suisse Intl Mono | 96px | 400 | 0.9 | -3.84px | Large monospace display; decorative numerals and accents |
| Code LG | Suisse Intl Mono | 16px | 400 | 1.2 | -0.48px | Inline code or technical callouts |
| Code MD | Suisse Intl Mono | 12.8px | 400 | 1.2 | -0.38px | Standard code blocks; fine detail |
| Code SM | Suisse Intl Mono | 11.2px | 400 | 1.2 | 0px | Uppercase code snippets; smallest monospace scale |

### Principles

- **Negative letter-spacing on display sizes** creates a compressed, high-impact silhouette; this tight tracking is a signature trait of the brand's visual identity
- **Monospace used sparingly** as a visual accent and for numerals; never as body copy
- **Inter Display chosen for its geometric precision**, aligning with the studio's technical, forward-thinking positioning
- **Line height varies by size**: display copy uses tight 0.9–1.0, body uses 1.2 for readability, uppercase metadata uses 1.88 for luxurious breathing room
- **Weight hierarchy keeps contrast minimal**: body copy stays at 400, headings at 500–600, maintaining typographic subtlety and elegance

## 4. Component Stylings

### Navigation

**Default State:**
- Background: `transparent`
- Text colour: `#000000` (or inherited from parent)
- Font size: `{typography.body-xs}` (12.8px)
- Font weight: 500
- Height: 60px
- Padding: 0
- Border: none
- Box-shadow: none
- Border-radius: `{rounded.none}`

The navigation bar is intentionally minimal and transparent, allowing content and background to show through. Text is small-capped and uppercase, maintaining visual hierarchy without visual weight.

### Link

**Default State:**
- Text colour: `{colors.muted}` (`#535353`) in light contexts; `{colors.ink}` (`#EEEDE4`) in dark contexts
- Font family: Inter Display
- Font size: 12.8px
- Font weight: 500
- Line height: 24px (1.88)
- Background: transparent
- Border: none
- Padding: 0
- Border-radius: `{rounded.none}`
- Text decoration: underline (inferred from link semantics; exact decoration not extracted)

**Hover State:**
- Colour changes are delegated to CSS custom properties (`--framer-link-hover-text-color`), allowing contextual adaptation
- Border-radius may apply via custom property (typically remains 0px)
- Background colour may be applied via custom property (typically transparent or inherited)

### Footer

**Default State:**
- Background: `{colors.primary}` (`#202020`)
- Text colour: `#000000` (or dark text over dark background; exact copy colour inferred as muted grey or white)
- Font size: 12px
- Font weight: 400
- Height: 360px
- Width: 1440px (max-content width)
- Padding: 0 40px (horizontal)
- Border: none
- Box-shadow: none
- Border-radius: `{rounded.none}`

The footer spans full content width with generous horizontal padding and a fixed height, providing stable, predictable footer real estate.

## 5. Layout Principles

### Spacing System

The spacing system uses a base unit of 4px with a geometric scale:

- `{spacing.xxs}` = 4px
- `{spacing.xs}` = 8px
- `{spacing.sm}` = 12px
- `{spacing.md}` = 16px
- `{spacing.lg}` = 20px
- `{spacing.xl}` = 24px
- `{spacing.xxl}` = 40px
- `{spacing.xxxl}` = 60px
- `{spacing.section}` = 80px
- `{spacing.band}` = 100px

**Usage contexts:**
- **Micro spacing** (`xxs`, `xs`, `sm`): margins between inline elements, padding within buttons, gaps in grid systems
- **Standard spacing** (`md`, `lg`, `xl`): padding within cards, margins between text blocks, internal component padding
- **Section spacing** (`xxl`, `xxxl`, `section`): margins between major content sections, full-bleed padding
- **Band spacing** (`band`): separating full-width visual bands or hero sections

### Grid & Container

- **Max content width:** 680px (measured at 1440px viewport); scales to 600px at 1280px
- **Column strategy:** Single column layout across all measured viewports; no multi-column grid declared
- **Section padding:** Consistent horizontal padding, typically 40px (`{spacing.xxl}`) on each side

Layouts are fundamentally single-column and typography-driven, with imagery and content flowing vertically. This reinforces focus and prevents cognitive load.

### Whitespace Philosophy

Whitespace is treated as a design material, not an absence. Large vertical gaps between sections (`{spacing.section}` to `{spacing.band}`) allow each piece of content to breathe and command full attention. Horizontal padding remains conservative, keeping layouts intimate and readable. The result is a gallery-like, unhurried scrolling experience that prioritizes contemplation over information density.

### Border Radius Scale

- `{rounded.none}` = 0px

All measured components use sharp, 90-degree corners. This creates a clean, technical aesthetic consistent with the brand's geometric typography and minimalist sensibility. No rounded radii are employed.

## 6. Depth & Elevation

**Shadow Strategy:** Color-blocking — depth comes from surface colour changes, not drop shadows. The design system uses no measurable box-shadows or layered elevation effects. Instead, visual hierarchy is achieved through:

- **Surface colour contrast** (`{colors.primary}` dark against `{colors.ink}` light)
- **Typography weight and size** variations
- **Accent colour overlays** (neon colours layered on imagery)
- **Whitespace and negative space** to separate zones

This creates a deliberately flat, graphic aesthetic that feels contemporary and digitally native.

### Opacity Levels

Three opacity values are employed systematically:

- **30% opacity** (`0.30`): Subtle overlay or muted state; used for background tints and disabled states
- **91% opacity** (`0.91`): Near-opaque; fine-tuning contrast or hover states
- **96% opacity** (`0.96`): Nearly full opacity; used for text and interactive states that require high readability

### Z-index / Layering

A basic stacking order is in place:

- **z-index 1–8:** Base layer through interactive components (modals, dropdowns)

The system employs a simple, linear layering strategy without deep nesting. The highest z-index measured is 8, suggesting that modals, sticky navigation, and overlays do not exceed this threshold. This simplicity reduces complexity and prevents z-index conflicts.

## 7. Do's and Don'ts

### Do

- **Use `{colors.primary}` as the dominant background** across page layouts; it anchors the visual system and ensures text readability
- **Set heading copy in `{colors.ink}`** (`#EEEDE4`) for maximum contrast and visual impact against dark backgrounds
- **Apply negative letter-spacing** (e.g., -1.02px on display sizes) to create the compressed, high-energy silhouette that defines the brand
- **Employ accent colours as overlays and graphic flourishes**, not as interface chrome or status indicators
- **Keep border-radius at 0px** throughout the system; sharp corners reinforce the geometric, technical character
- **Build with single-column layouts** unless explicitly designing a multi-column grid; keep focus tight and content hierarchical
- **Use monospace typography sparingly** — it functions as a visual accent, not body text
- **Respect the spacing scale**; use multiples from the predefined system rather than arbitrary pixel values
- **Layer interactive states via CSS custom properties** to allow contextual colour adaptation

### Don't

- **Don't soften corners** with rounded borders; the system is intentionally sharp and angular
- **Don't use shadows** to create depth; rely instead on surface colour contrast and whitespace
- **Don't create a semantic status ramp** (error/success/warning) using the available colours — the system does not declare such roles
- **Don't deploy accent colours as functional UI elements**; reserve them for decorative and expressive purposes
- **Don't reduce letter-spacing on body copy**; the negative tracking is reserved for display sizes and creates visual drama at scale only
- **Don't exceed a single content column** without explicit multi-column design; vertical scrolling is the primary navigation mode
- **Don't apply heavy shadows or blur effects**; the visual language is clean, flat, and graphic
- **Don't mix font families within a single text block** unless intentionally creating contrast
- **Don't decrease line height below 0.9 on display text** or below 1.2 on body text; readability must remain paramount

## 8. Responsive Behavior

### Breakpoints

| Viewport Width | Column Width | Key Changes | Notes |
|---|---|---|---|
| 375px (Mobile) | 260px | Navigation shows 6 items; heading size stable at 13px equivalent; body text at 12px | Tight content column; full-screen imagery remains dominant |
| 768px (Tablet) | 260px | Navigation reduces to 3 visible items; heading and body sizes unchanged | Modest shift in nav density; content column remains narrow |
| 1024px (Laptop) | 260px | Navigation still 3 items; typography unchanged | Intermediate breakpoint with minimal visual shifts |
| 1280px (Desktop) | 600px | Navigation still 3 items; content column expands to 600px | Meaningful expansion of reading width; typography remains stable |
| 1440px+ (Large Desktop) | 680px | Navigation returns to 6 items; content column expands to 680px | Full feature set; optimal reading width |

**Pattern:** The design system prioritizes typography stability and content focus across breakpoints. Rather than cascading size reductions, heading and body text remain fixed, and the layout adapts by expanding the content column width on larger screens. Navigation link visibility decreases slightly at mid-range viewports but returns to full visibility on large screens.

### Touch Targets

No explicit touch target sizes were extracted from the design tokens. Navigation items and links inherit their natural height from their typography (12.8px for body-xs links, 60px for the navigation bar itself). These should be assumed to meet minimum 48px touch targets on mobile, though specific padding around links was not measured.

### Collapsing Strategy

- **Mobile (375px):** Single column; full-width content blocks; imagery scales to fit viewport; navigation remains horizontal with all items visible or symbol-only
- **Tablet (768px–1024px):** Slight nav compression; content column tightens slightly; section padding may reduce
- **Desktop (1280px+):** Content column expands gracefully; full navigation restored; generous whitespace returns

The layout does not employ a hamburger menu or sidebar collapse; navigation remains visible across all breakpoints. This reflects a content-first, gallery-like design philosophy where navigation is treated as part of the visual composition rather than a functional overlay.

## 9. Agent Prompt Guide

### Quick Color Reference

- **Primary CTA & Brand Accent:** Primary (`#202020`) — dark charcoal, dominant surface
- **Heading & Display Text:** Ink (`#EEEDE4`) — warm off-white, maximum contrast
- **Body Copy:** Body (`#5C5C59`) — mid-tone grey
- **Link:** Link (`#0000EE`) — standard web blue
- **Decorative Accents:** Accent-1 through Accent-6 (orange `#FF5500` through green `#00FF37`) — used for graphic overlays and visual flourishes only
- **Section Band:** Surface Alt (`#2722AB`) — deep purple-blue, rhythm-breaking alternation

### Iteration Guide

1. **Start with `{colors.primary}` backgrounds** and `{colors.ink}` text; this is the foundational contrast that defines the system
2. **Apply negative letter-spacing** (`-1.02px` to `-3.84px`) only to display-size headings; keep body tracking at 0
3. **Use `{rounded.none}`** (0px border-radius) everywhere; sharp corners are non-negotiable
4. **Build single-column layouts by default**; expand to multi-column only when explicitly required
5. **Reserve accent colours for graphic overlays** and decorative elements; never use them as status indicators or functional UI chrome
6. **Layer typography using weight and size**, not colour shifts; keep the colour palette restrained
7. **Apply spacing from the predefined scale** (`{spacing.md}`, `{spacing.xl}`, etc.); never use arbitrary pixel values
8. **Avoid shadows and blur**; rely on surface colour and whitespace for depth
9. **Use monospace typography only as a visual accent** at display scales or for technical callouts; never for body copy
10. **Test line height ratios**: display (0.9–1.0), body (1.2), metadata (1.88); these ratios are precise and load-bearing

## 10. Known Gaps

- **No semantic status colours declared.** The design system does not expose error, success, warning, or info colours. The extracted palette is decorative and does not support form validation or alert states.
- **No gradients or mesh overlays measured.** All colour appears as flat, solid surfaces or simple overlays.
- **Seven accent colours extracted but not assigned a functional role.** Accent-1 through Accent-6 appear in imagery overlays and graphic contexts but are not bound to specific UI patterns. Their usage is decorative and contextual.
- **Interaction states partially documented.** Link :hover states are delegated to CSS custom properties; exact colour values for hovered links were not statically measured in the extraction.
- **No disabled, focus, or active states captured.** Only :hover was readable from stylesheets; other interactive states are absent from the extraction.
- **Surfaces behind authentication not visited.** The design system is documented from public-facing pages only; logged-in experiences or gated content areas are not represented.
- **No elevation or shadow system.** The site uses flat, colour-based depth exclusively; no box-shadow values were extracted or measured.
- **Gradient and mesh effects not extracted.** Imagery overlays may use gradients, but none were measured in the CSS token extraction.
- **Button and form component details incomplete.** The extraction provided navigation and link styles but did not capture dedicated button, input, or form field components. These were inferred from visual inspection only and are not covered in detail here.
- **Breakpoint strategy measured at five discrete widths.** No intermediate breakpoints or fluid scaling rules were captured; the table represents measured snapshots, not a continuous responsive curve.