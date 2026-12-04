---
name: minimal-core
description: Follows the Minimal design system (Build Minimal) when designing or building UI. Load before any UI generation, layout, styling, or design decision.
---

# Minimal: core skill

Read `core/DESIGN.md` (the canon) and `core/ANTI-PATTERNS.md`. Apply them to
every UI output. The canon is normative: MUST rules are never broken, SHOULD
rules need a stated reason to break.

Workflow for any UI task:

1. **Decide**: state the screen's one primary action and one visual dominant before writing code.
2. **Token**: generate tokens against `schema/tokens.schema.json` (fewer is better; <30 tokens for a typical app).
3. **Build**: apply the canon. Check the anti-pattern catalog when in doubt.
4. **Verify**: run `minimal-review` (or `ngcorex build --dry-run` for tokens) before declaring done; state the pass.

Platform specifics come from packs in `packs/` (e.g. `packs/web`), loaded separately, never overriding the canon.
