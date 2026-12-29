---
name: sde-html
description: >-
  Semantic HTML5 and web accessibility workflow. Use when structuring document
  landmarks, interactive forms, ARIA attributes, metadata/SEO tags, or
  preventing XSS and layout-shift regressions.
---

# HTML Front-End Skill

## Core Mental Model
- **Semantics before styling**: choose elements for their meaning and built-in keyboard/screen-reader behavior (`<button>`, `<a href>`, `<nav>`, `<main>`, `<section>`, `<dialog>`) instead of `<div onclick>`.
- **Progressive enhancement**: valid, well-structured HTML should remain readable and navigable even before CSS/JS hydrate.

## Key Primitives & Workflows
1. **Document & Landmarks**:
   - Single `<h1>` per page (or clear section hierarchy `h1 → h2 → h3` without skipping levels).
   - Use `<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, `<footer>` so assistive tech can jump between regions.
2. **Forms & Native Controls**:
   - Pair every input with `<label for="...">`, set appropriate `type` (`email`, `url`, `search`), `autocomplete`, and native validation attributes (`required`, `minlength`, `pattern`).
   - Use `<button type="button">` for non-submit actions inside `<form>` to avoid accidental form submission.
3. **Performance & Security**:
   - Set explicit `width` / `height` (or `aspect-ratio`) and `loading="lazy"` on below-the-fold `<img>` to prevent CLS.
   - Add `rel="noopener noreferrer"` on `target="_blank"` links; never inject untrusted strings into `innerHTML`.

## Production Pitfalls
- **Clickable `<div>`s**: miss `Enter`/`Space` keyboard activation, focus ring, and `role="button"`.
- **Missing `alt` text**: decorative images need `alt=""` (empty, not omitted); informative images need concise descriptions.
- **Broken modal accessibility**: custom modals without `role="dialog"`, `aria-modal="true"`, `Escape` handling, and focus restoration trap or lose keyboard users.

## Verification Checklist
- [ ] Full page is navigable via `Tab` / `Shift+Tab` / `Enter` / `Escape` without mouse.
- [ ] Zero duplicate `id` attributes and all form controls have associated labels.
- [ ] External links, images, and `<dialog>` / modal ARIA attributes validated.
