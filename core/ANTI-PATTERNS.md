# Anti-pattern catalog

Patterns that mark AI-generated UI. If you're about to produce one, stop and
fix the underlying decision instead. Each entry: **smell → cause → fix**.

## Composition

- **AP-1 Everything is a card.** Cause: boxes used as layout instead of whitespace. Fix: remove containers until grouping genuinely fails (Canon 1.4, 2.4).
- **AP-2 Centered-everything hero + 3-column features + testimonial strip.** Cause: template recall, not design. Fix: design the page's one decision first; cut sections that don't serve it.
- **AP-3 Equal-weight rows.** Cause: no hierarchy pass. Fix: pick the dominant, demote the rest (Canon 1.1–1.2).

## Decoration

- **AP-4 Purple-to-blue gradient + glassmorphism on everything.** Cause: "premium look" recall. Fix: flat surfaces, one accent with a job (Canon 4.2, 4.5).
- **AP-5 Emoji as UI (🎯 in section headers, ✨ in buttons).** Fix: real icons only where they carry meaning; otherwise text.
- **AP-6 Rounded-everything (pill cards, 24px on everything).** Cause: friendliness recall. Fix: one radius scale; radius follows surface size (see schema).
- **AP-7 Decorative motion** — floating blobs, parallax on scroll, entrance animations per element. Fix: motion explains change or it's cut (Canon 5.1).

## Typography & color

- **AP-8 Five font weights, four sizes, one screen.** Fix: Canon 1.3, 3.1–3.2.
- **AP-9 Rainbow accents** — teal buttons, orange badges, purple links, pink tags. Fix: one accent + semantics (Canon 4.1).
- **AP-10 Gray-on-gray contrast theater** — unreadable placeholders at 3:1. Fix: Canon 4.3.

## Content

- **AP-11 Marketing voice in UI** ("Unlock your full potential!"). Fix: state what it does (Canon 6.1–6.3).
- **AP-12 Explainer walls** — tooltips, info boxes, and helper text for an interface that should explain itself. Fix: cut text, fix the UI.

## Process

- **AP-13 Token soup** — 47 colors, 12 spacing values generated wholesale. Fix: derive from scales in `schema/tokens.schema.json`; fewer than 30 tokens for a typical app.
- **AP-14 Framework-default styling shipped as "design".** Fix: a design pass happened only if tokens + canon checklist were applied.
