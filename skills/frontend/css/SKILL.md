---
name: sde-css
description: >-
  Modern CSS architecture and responsive layout workflow. Use when building
  design tokens (CSS custom properties), Grid/Flexbox layouts, dark/light
  theming, fluid typography, or debugging specificity, overflow, and z-index.
---

# CSS Front-End Skill

## Core Mental Model
- **Token-first styling**: define colors, spacing, radii, and typography scales as `:root` CSS custom properties (`--bg`, `--fg`, `--accent`) and switch themes via `[data-theme="dark"]` attributes.
- **Layout by intent**: use **Flexbox** for 1-D alignment/distribution and **CSS Grid** (`grid-template-columns: repeat(auto-fit, minmax(..., 1fr))`) for 2-D structure.

## Key Primitives & Workflows
1. **Cascade & Specificity Discipline**:
   - Keep selectors flat (single class `.card-title`, state classes `.is-open`, or `@layer`)—avoid deep descendant chains and `!important`.
   - Use `box-sizing: border-box` globally and logical properties (`margin-inline`, `padding-block`) where appropriate.
2. **Responsive & Fluid Design**:
   - Use `clamp(min, preferred, max)` for fluid typography and container padding across mobile/desktop without brittle breakpoints.
   - Guard against horizontal overflow (`min-width: 0` on Grid/Flex children, `overflow-wrap: anywhere` on long URLs/code).
3. **Motion & Accessibility**:
   - Animate only compositor-friendly properties (`transform`, `opacity`)—never animate `width`, `height`, or `top/left`.
   - Respect `@media (prefers-reduced-motion: reduce)` for transitions and reveal animations.

## Production Pitfalls
- **Flex/Grid blowout**: flex/grid items default to `min-width: auto`, causing long `<pre>` or text blocks to push containers wider than `100vw`; add `min-width: 0`.
- **`z-index` wars**: arbitrary `z-index: 99999` inside nested `transform`/`opacity` stacking contexts; centralize z-index scale tokens (`--z-header`, `--z-modal`).
- **`100vh` mobile jump**: use `100dvh` instead of `100vh` for full-viewport mobile drawers/heroes.

## Verification Checklist
- [ ] Zero horizontal scrollbar at `375px`, `768px`, and `1440px` viewports.
- [ ] Light and dark themes meet WCAG AA contrast (≥ 4.5:1 for body text).
- [ ] Focus-visible outlines (`:focus-visible`) remain clearly visible on all interactive elements.
