# Minimal: web pack

Platform rules for web UI (HTML/CSS/JS, any framework). These refine the
canon in `core/DESIGN.md`; they never contradict it. On conflict, canon wins.

## W1. Tokens and CSS

- W1.1 MUST: all colors, spacing, radii, and type sizes come from tokens; no raw values in component styles.
- W1.2 MUST: emit tokens as CSS custom properties in `@layer tokens` (the ngCorex default), never as inline styles.
- W1.3 SHOULD: no CSS-in-JS for tokens; the schema file is the single source.

## W2. Layout

- W2.1 MUST: max content width on reading surfaces (prose, forms): 65-75ch. Full-bleed only for genuinely spatial content (galleries, canvases, maps).
- W2.2 MUST: page containers center with equal side padding ≥ the `lg` spacing token.
- W2.3 SHOULD: prefer flex/grid gaps over margins for sibling spacing (gap expresses the relationship; margins accumulate).
- W2.4 SHOULD: no fixed viewport-height sections except heroes; content grows naturally.

## W3. Typography

- W3.1 MUST: rem-based sizes, 16px root; no px font sizes outside the token file.
- W3.2 SHOULD: fluid type only via one mechanism (`clamp()` on the display size); not per-element.

## W4. Color and surfaces

- W4.1 MUST: dark mode via token swap only; no component-level color overrides. If the token set has no dark values, dark mode does not exist (ship light only).
- W4.2 SHOULD: shadows limited to one elevation step. Depth comes from layering and spacing, not shadow stacks.

## W5. Interaction

- W5.1 MUST: focus-visible styles on every interactive element, using the accent token.
- W5.2 MUST: interactive hit targets ≥ 44×44px on touch viewports.
- W5.3 SHOULD: hover states adjust one property (background or underline); no transform/scale on hover except for genuinely spatial elements.

## W6. Performance and motion

- W6.1 SHOULD: animate only `transform` and `opacity`; everything else is a reflow and gets cut first.
- W6.2 MUST: no layout-shifting entrance animations; content is visible without JS animation running.

## W7. Framework notes

- W7.1 Tailwind: map the spacing scale to Tailwind's default 4px steps directly; do not extend the scale with arbitrary values (`p-[13px]` is a violation).
- W7.2 React/Vue/Svelte: keep tokens in CSS; components read them via custom properties, not via JS theme objects.
