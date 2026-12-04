---
name: minimal-review
description: Audits UI output against the Minimal design system canon. Run before shipping any UI built under the Minimal system.
---

# Minimal — review skill

Audit the given UI against the canon. For each numbered rule in `core/DESIGN.md`, check compliance; scan `core/ANTI-PATTERNS.md` for hits.

Output format:

```
PASS/FAIL per MUST rule (never partial — a failed MUST blocks shipping)
violations of SHOULD rules, each with a fix
anti-pattern hits, each with the AP id and the fix
verdict: SHIP | FIX THEN SHIP (with ordered fix list)
```

Be strict. The value of this system is that it holds the line; a lenient pass destroys it.
