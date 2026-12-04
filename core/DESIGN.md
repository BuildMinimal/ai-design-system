# The Minimal Canon

The rules an AI agent follows when designing or building UI. Rules are numbered
and testable — an agent (or a validator) can check compliance. "SHOULD" rules
may be broken only with a stated reason; "MUST" rules are never broken.

---

## 0. Prime directive

**Every element earns its place. If you can't state what an element does for
the user, delete it.** Decorate less. Decide more. A Minimal screen with one
clear action beats a rich screen with five competing ones.

## 1. Hierarchy

- 1.1 MUST: one primary action per screen. Everything else is secondary or tertiary — visually quieter.
- 1.2 MUST: exactly one visual dominant per screen (one big number, one headline, one subject). Nothing else competes with it.
- 1.3 SHOULD: at most 3 text sizes on one screen (with distinct roles: title / body / caption).
- 1.4 SHOULD: hierarchy from size, weight, and whitespace — not from borders, boxes, and backgrounds. Reach for a box only when grouping fails without it.

## 2. Spacing & layout

- 2.1 MUST: one spacing scale, in multiples of 4px (4, 8, 12, 16, 24, 32, 48, 64). No arbitrary values.
- 2.2 MUST: whitespace between groups ≥ whitespace within groups. If a gap doesn't express a relationship, it's wrong.
- 2.3 MUST: container padding ≥ 2× the smallest internal gap.
- 2.4 SHOULD: no more than 2 nesting levels of visual containers (cards-in-cards is a violation).
- 2.5 SHOULD: align to a single edge or center axis; mixed ragged alignment is a violation.

## 3. Typography

- 3.1 MUST: 1–2 font families total. System font stack is the default and needs no justification.
- 3.2 SHOULD: type scale built from a single ratio (e.g. 1.25×). Derived, not hand-picked.
- 3.3 MUST: body text ≥ 16px, line-height ≥ 1.4.
- 3.4 SHOULD: no all-caps except short labels (≤ 2 words); no letter-spacing on body text.

## 4. Color

- 4.1 MUST: 1 accent color + neutral grays by default. Semantic colors (success/warning/error) are the only additions.
- 4.2 SHOULD: color carries meaning, not mood. If removing the accent leaves the design working, the accent is decoration — cut it or give it a job.
- 4.3 MUST: text contrast ≥ 4.5:1; large text ≥ 3:1.
- 4.4 SHOULD: at most 2 grays in a surface hierarchy (page / surface); more means the structure is wrong.
- 4.5 MUST: no gradients as primary surface treatment. (Subtle, single-hue depth is allowed; decorative multi-hue is not.)

## 5. Motion

- 5.1 SHOULD: motion only to explain change (where something came from / went). Motion that only entertains is cut.
- 5.2 MUST: duration 150–300ms for most transitions; no bounce/overshoot on functional UI.
- 5.3 MUST: respect `prefers-reduced-motion`.

## 6. Content

- 6.1 MUST: sentence case everywhere except logos.
- 6.2 SHOULD: buttons start with a verb ("Save draft", not "Draft saving").
- 6.3 SHOULD: delete more words than you keep. Empty states, errors, and labels each get one sentence.

## 7. Enforcement

- 7.1 MUST: before shipping, run the Review checklist (`skills/minimal-review`) or a conforming validator against the output. State the pass.
- 7.2 SHOULD: generate tokens against `schema/tokens.schema.json`; validate with a conforming tool (e.g. ngCorex `build --dry-run`).
- 7.3 When a platform pack exists (web, SwiftUI, …), its rules refine — never contradict — this canon. On conflict, canon wins.
