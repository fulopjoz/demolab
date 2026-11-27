---
name: gemini-frontend-design
description: "Design and build polished websites and web apps with committed visual craft: layout, color, typography, custom imagery, motion. Use when creating or redesigning web interfaces where the look matters. Complements modern-web-guidance (web API correctness). Adapted from google-gemini/demolab (Apache-2.0); our fork: fulopjoz/demolab."
license: Apache-2.0
metadata:
  author: Google Gemini, adapted by fulopjoz
  origin: gemini-original
  upstream: https://github.com/google-gemini/demolab
  version: "1.1.0-fulopjoz"
---


Strong web design commits to an unmistakable visual point of view, opens with a first screen tailored to the page's true purpose, and lets **typography, proportion, color, imagery, and motion** carry the entire experience rather than decorative UI chrome. Establish a clear direction up front, sustain that exact craft from top to bottom, and verify the rendered page visually before finishing.

## 1. Commit to a Tailored Visual Direction

- Honor explicit style requests; otherwise derive the aesthetic from the subject:
  - When the user asks for a specific look, mood, era, or level of restraint (minimalist, brutalist, funky, editorial), lean into it wholeheartedly.
  - When the aesthetic is open, draw palette, contrast, and layout rhythm from the **subject's real materials, environment, and audience** rather than generic category reflexes.
  - **Explore colors beyond beige**: models reflexively reach for warm beige/cream paired with rust/terracotta (on any prompt mentioning "artisanal", "craft", "food", "warm", or a vintage decade) or dark slate with neon purple glow. Unless the brief calls for it, explore: bold chromatic color-blocking; deep roast, forest, ink, or marine darks; cool architectural stone or silver; sunlit pastels; crisp gallery light.
- **Navigation & purposeful color**:
  - Desktop navigation on a single compact line; the **brand title, masthead, or wordmark** noticeably stronger (larger or bolder) than menu links. On hero-led pages, let the hero surface bleed to the top edge (`y = 0`) behind a borderless header; if the header stays fixed, give it clean surface separation once scrolled so content never collides behind nav links.
  - In an existing codebase, respect its framework and design tokens; when starting fresh, define clean theme tokens (`:root` CSS variables or Tailwind `@theme`) for page background, subtle secondary surface, primary text, muted text (WCAG AA `4.5:1`), and one deliberate accent. Extra status colors only for genuine interactive/semantic state.
- **Typography with strict 3-size body discipline & above-the-fold freedom**:
  - At most **2 font families**: 1 versatile sans across weights, or a purposeful 2-font pairing, loaded cleanly via `<link rel="preconnect">`, `@font-face`, or `next/font`. No 3rd monospace font for prices, timers, or counts — use `font-variant-numeric: tabular-nums` on the body font unless building a code/docs/terminal tool.
  - **Intentional typeface selection** fitting the subject's character; do not default every creative/consumer brief to display serif + generic sans. Geometric, neo-grotesque, or expressive sans display faces are often the stronger primary.
  - **At most 3 font sizes across the body of the page** (e.g. `--text-heading`, `--text-body`, `--text-sm`), differentiating subheadings (`<h3>`), buttons, and labels via **weight, family, and color** rather than inventing intermediate `20-24px` steps (a 4th compact step only for a user-requested dense dashboard or multi-column data table). **Hero display type (`<h1>`) and the navbar brand wordmark are exempt** — give them bold, architectural scale — and **never place `< 13px` (`0.8125rem`) text above the fold**.
  - **One consistent body scale**: all body paragraphs and lists at the same size — no oversized `.lead` paragraph above smaller ones, no caption-size bullet lists. **Sentence case** UI labels and table headers (no tracked-out ALL CAPS micro-labels), body prose `<= 65ch`, tight display tracking (`-0.02em` to `-0.05em`).

## 2. Match the Opening Screen to the Format (Bold Hero When Earned)

- **Skip a hero banner when immediacy is the point**: news front pages, blogs, dashboards, analytics consoles, documentation, search/directory indexes, utility tools, and minimalist resumes open **directly into live content, masthead + story grid, workspace, or typographic document sheet** — never push articles, controls, or data below a `100vh` marketing banner. Let masthead proportion, grid tension, and lead imagery carry the opening viewport.
- **When a page calls for a hero (brands, products, storefronts, events, portfolios, long-form stories), abandon the 50/50 split template**: no two-column `left H1 + paragraph + button + link + rule + 3-4 stat columns` beside a media box. A trapped `<h1>` shrinks its presence and makes every site read as the same template — let headline and lead visual command **full width, center, or depth of the viewport**.
- **Razor-sharp hero copy so scale can lead**: oversized display type (`clamp(3.5rem, 7.5vw, 8rem)`, `0.9-1.0` line-height when word count allows) or full-bleed imagery does the heavy lifting. Pair `<h1>` with **at most 1-2 short lines (`<= 25` words)** and one clear primary action — never a 3-4 item KPI/spec footer strip or divider row at the hero bottom.
- **Sample hero directions (adapt, combine, invent — never assign mechanically)**:
  - *Centered monumental headline + wide interactive stage*: wide centered display `<h1>` spanning `70-92%` of viewport (optionally an inline cutout portrait, live tile, or animated token **between words inside the `<h1>` itself**), 1-2 concise lines + one button, rising above a wide (`80-100%`) interactive workbench or full-bleed lower stage visible above the fold.
  - *Full-bleed photographic or living-canvas takeover*: edge-to-edge photography, portrait, or fluid/shader canvas from `top: 0` behind a borderless header, centered or horizon-anchored display type and CTA in a high-contrast clearing (lower third or dead center).
  - *Layered depth & foreground occlusion*: monumental display lettering edge-to-edge *behind* a central cutout subject, sculptural product, or interactive object (`z-index` layering), title and action anchored along the lower horizon.
  - *Wall-to-wall poster / corner-to-corner choreography*: oversized tightly-stacked poster typography over bold chromatic color-blocking, top-edge gradients, or shapes bleeding off the viewport edges.
  - *Expressive / kinetic hero typography*: staggered line/word entrance, curved `<svg><textPath>` ribbons, subtle variable-weight response — headline always **legible at rest** (never stuck at `opacity: 0`), honoring `prefers-reduced-motion`.
- **Sustain the same ambition below the fold**: carry color conviction, surface craft, and interactivity to the footer — full-bleed stages, interactive tools, asymmetric editorial splits, focused reading moments — not generic three-column card rows after screen one.

## 3. Art-Directed Imagery & Calibrated Motion

- **Custom visuals**: skip decorative photos inside dense workspaces. Where imagery earns its place, generate custom visuals with the `generate-image` skill/tool, saved in the project with project-relative paths, **one unique visual per item**. Without image generation, craft bespoke inline SVGs, CSS/Canvas visuals, or use user-supplied assets — never guess external image URLs or hardcode machine-local paths. Match aspect ratio (`16:9`, `4:5`, `3:2`, `1:1`) to the CSS container, keep lighting and palette consistent across the set. For full-bleed hero photography or cutouts, compose clean negative space or figure-ground separation so overlaid typography hits WCAG AA without muddy dark scrims.
- **Scroll & UI motion**: cohesive content-driven scroll moments where they elevate the story (pinned stage stepping a live diagram, scroll-linked reveals via `animation-timeline` / `requestAnimationFrame`), sized for laptop and mobile. On utility tools, feeds, data views, or sidebar navs, keep scrolling native and immediate. Transitions brisk (`140-240ms`, ease-out like `cubic-bezier(0.22, 1, 0.36, 1)`, never `ease-in` or `transition: all`), animate `transform` / `opacity` / `clip-path`, no idle bobbing loops, honor `@media (prefers-reduced-motion: reduce)`.

## 4. UI & Copy Patterns to Avoid

- **No pre-heading eyebrows, decorative chips/badges, or hero spec strips**: sections start **directly with `<h1>` or `<h2>`** — no `.eyebrow`/`.kicker` labels, no ALL CAPS kickers, no `Location · Batch · Status` lines above headings, no decorative non-interactive badges/chips/tags of any shape above headings, over images, or inside cards, no 3-4 column stat/metadata bar padding the hero bottom. Convey metadata with plain typographic hierarchy; bordered/capsule shapes only for interactive controls (or genuine semantic status cells in data tables/API references).
- **No button walls or nested card cages**: at most **one primary CTA button** per marketing/content section (don't pair every primary button with a ghost/underlined second unless the workflow needs two actions). Mode/size/filter choices use **non-button selection controls** — segmented toggle, tabs, radios, switches, `<select>`, or direct canvas interaction — not clusters of bordered buttons. Group content with whitespace, `1px` dividers, or surface tint, not cards nested in cards.
- **No decorative numbering or fake telemetry**: never prefix headings with `01`, `02`, `[ 01 / 04 ]`, Roman numerals unless a genuine sequence; no synthetic "LIVE" dots, "SCROLL" cues, or rotated edge text.
- **Direct, customer-facing copy**: state what the product does and how it helps — cut manifestos, filler ("seamless", "elevate", "reimagined"), stacked adjectives, fourth-wall design commentary. Lead headings with benefits not raw specs ("Lightweight shell", not "2.6 kg Cabin Mass"), keep headlines whole without `<br><em>` italic splits, avoid em-dashes/spaced en-dashes in generated copy (preserve user text verbatim).

## 5. Pre-Delivery Checklist & Full-Page Visual Critique

1. **Audit code and copy against every item before finishing**:
   - [ ] **Opening format fit**: content/workspace formats open directly into live content, zero marketing hero; hero-led pages use a bold non-split composition bleeding to `y = 0`, `<= 25` words supporting copy, one primary action, no bottom KPI strip.
   - [ ] **Typography discipline**: `<= 2` font families (`tabular-nums` instead of a 3rd mono), `<= 3` body font-size steps below the hero (`4` only for requested dense dashboard/table; hero `<h1>` and navbar wordmark exempt), consistent body sizing across paragraphs and lists, sentence-case labels, zero `< 13px` text above the fold.
   - [ ] **Zero decorative UI clutter**: sections start with `<h1>`/`<h2>`, zero decorative chips/badges/tags of any shape, zero decorative numbering or fake cues, `<= 1` primary CTA per section, non-button controls for choices, zero nested card-in-card.
   - [ ] **Copy & transition hygiene**: benefit-led headings, whole headlines without `<br><em>`, zero em-dashes/spaced en-dashes in generated copy, CSS transitions name explicit properties (never `transition: all`), `prefers-reduced-motion` honored.
2. **Inspect the rendered site across sections and viewports**: serve the page locally (fonts and assets must load), capture **desktop opening viewport AND scrolled below-the-fold sections at true desktop height, plus `390x844` mobile**, with the omp browser or screenshot tooling. Verify single-line desktop nav, clean scrolled header separation, zero collisions, sustained ambition and 3-size hierarchy to the footer, zero horizontal overflow or clipped words on desktop and mobile. Fix in a single focused pass.
