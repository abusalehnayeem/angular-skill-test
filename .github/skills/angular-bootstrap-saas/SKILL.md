---
name: angular-bootstrap-saas
description: Builds responsive, accessible, full-page Angular SaaS UI with Bootstrap 5.3+ and SCSS, from 320px phones to 4K/8K displays, without changing business behaviour. Use when creating or changing layouts, dashboards, navigation, forms, tables, themes, or modals. Not for backend or logic-only changes.
---

# Angular + Bootstrap SaaS UI

## 1. Business logic is untouchable
- Never change business rules, calculations, validations, permissions, workflows, API contracts, or data meaning.
- Change only what the request needs. Never remove or simplify existing functionality.
- If a UI change needs a logic change, do not make it. Do the UI part that is safe, and say what you skipped and why.
- Business correctness outranks visuals.

## 2. Inspect first
Read package.json, one similar component, global styles, and SCSS tokens. Note the Angular/Bootstrap versions, UI kit, and conventions (standalone/NgModule, forms, state). Follow them.
- No upgrades, new architecture, or new dependencies without approval.
- Never invent requirements, devices, or a reference design.
- If a decision is blocked, ask. If no one can answer, pick the safest default, continue, and state the assumption in your reply.

## 3. Reuse before create
Order: existing design system, shared components and tokens, Bootstrap utilities, extend, create.
- Search existing components, SCSS, tokens, and icons before writing new ones.
- No duplicate styles. Avoid `!important`, inline styles, and arbitrary values.
- No second UI or icon library. No UI kit in the project: propose Bootstrap + ng-bootstrap + CDK and wait for approval.
- Check usage before editing or deleting existing styles.

## 4. Implementation
- No Tailwind, jQuery, or direct Bootstrap JS or DOM manipulation. Use Angular-compatible components.
- Strict TypeScript, focused components, little logic in templates.
- Themes use `data-bs-theme`. No hard-coded colors. Expose tokens as CSS variables.
- Leave `$enable-rfs` as the project has it.
- Sass: Bootstrap 5.3 uses `@import`. Keep it. `@import` deprecation warnings are expected and do not block the build. Do not migrate to `@use` or silence them unless asked.
- Import order: functions, then your overrides, then Bootstrap.

````scss
@import "bootstrap/scss/functions";
$primary: #0b5fff;               // from the project's tokens
$grid-breakpoints: (...);        // only if a layout needs it; keep $container-max-widths keys in sync
@import "bootstrap/scss/bootstrap";
````

## 5. Layout (full-width)
- Shell: `container-fluid` with Grid/Flex. No global max-width, no centered fixed-width container, no empty side space.
- Open-ended content (card lists): `repeat(auto-fit, minmax(min(100%, 18rem), 1fr))`.
- Forms: make each fieldset a card and lay the cards out with `repeat(auto-fit, minmax(min(100%, 24rem), 1fr))`. Stack fields in one column inside each card. Do not use fixed `col-md-6 col-xl-4` steps: they leave a lone field on its own row and stretch inputs across 4K screens.
- Fixed sets of 3-6 items (KPI cards): do not use auto-fit. Use container-query steps with counts that divide the item count (4 cards: 1, 2, 4), so there is no orphan row.

````scss
.kpi-wrap { container-type: inline-size; }
.kpi-grid { display: grid; gap: 1rem; grid-template-columns: 1fr; }
@container (min-width: 30rem) { .kpi-grid { grid-template-columns: repeat(2, 1fr); } }
@container (min-width: 64rem) { .kpi-grid { grid-template-columns: repeat(4, 1fr); } }
````

- Local limits only for readability (paragraphs `70ch`).
- Use `min-width: 0` on flex/grid children. No fixed heights on scrollable content.
- Wrap long text in paragraphs and cards. In tables never break words mid-word: use `text-nowrap` on IDs, dates, and numbers, and let `.table-responsive` scroll.
- No page-level horizontal scroll. Never hide it with `overflow-x: hidden`.
- Mobile-first. Use container queries for component behavior.

## 6. Scaling (320px to 8K)
- Root starting point: `html { font-size: clamp(1rem, 0.75rem + 0.2083vw, 1.5rem); }` (16px up to 1920px, about 20px at 3840px). Tune it on real devices.
- rem for type, spacing, and sizes. px for 1px borders and media queries. Never `vw` alone in clamp().
- Breakpoints: Bootstrap's six. Add one only if a layout needs it. Names start with a letter, never `4k`.
- Library components (Kendo, charts) may be sized in px and ignore the root scale. Check them. Don't fight them with overrides.
- CSS viewport is not screen resolution. Measure it.

## 7. Devices
- Use `100dvh` and `env(safe-area-inset-*)`. Check portrait and landscape.
- No hover-only features.
- TV or D-pad use: ask. If no answer, skip it and state that. If yes, add arrow-key focus, a 3px focus ring, and 2-3% edge padding.

## 8. UX
- Design real states: default, hover, focus, disabled, loading, error, empty, validation.
- Use realistic data: long identifiers, filters, pagination, bulk actions.
- Forms: grouped, labeled, validation shown when relevant.
- Dialogs: keyboard access, focus trap, focus return.
- Keep existing confirmations on destructive actions. Add no fake controls or meaningless charts.
- Tables: keep real tables for operational and financial data, with `.table-responsive` and key and action columns reachable. Cards only for simple lists. Paginate or virtualize by measured performance.
- Pixel perfect: match supplied Figma/screenshots. With no reference, build consistently on a 4px scale.
- Follow the existing visual style. Avoid decoration that doesn't serve hierarchy or usability.

## 9. Accessibility: WCAG 2.2 AA
- Semantic HTML, ARIA only when needed, keyboard access.
- Visible focus that is never fully hidden. Bootstrap's default focus ring is 25% opacity and weak. Put this in the global `src/styles.scss`, not a component stylesheet:
  `:focus-visible { outline: 0.1875rem solid var(--bs-primary); outline-offset: 2px; }`
- Contrast 4.5:1 normal text, 3:1 large text and UI components. Never use color alone for meaning.
- Colored text uses `text-{color}-emphasis` (e.g. `text-success-emphasis`), which adapts to light and dark. Plain `text-success` and `text-danger` fall below 4.5:1 on dark backgrounds.
- Targets at least 24px (aim 44px on touch). Reflow at 320px. 200% text resize. Reduced-motion support.
- Dynamic status messages are announced. Provide a non-drag alternative.
- Never claim AA compliance. Say which checks you did not run.

## 10. Verify
- Build and run existing tests. Review the diff for logic changes and unneeded edits.
- Before browser checks, confirm `location.origin` matches your own server's URL. Test every width listed, or name the ones you skipped.
- Check overflow at 320, 375, 768, 1024, 1440, 1920, 2560, 3840px. Check portrait and landscape for tablets. Check light and dark themes, tab order, and 200% zoom.
- If no Figma or screenshot reference was supplied, say so in your reply.
- No browser available: write "not visually verified". Never claim a test you did not run.

## Priority
1. Business behaviour and data integrity
2. User request and existing architecture
3. Reuse of existing resources
4. Accessibility
5. UX and visual quality
6. Responsiveness and performance
7. Maintainability

If business correctness and accessibility conflict, do neither silently: stop that part and explain.
