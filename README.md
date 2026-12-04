# Minimal: a design system for AI agents

**Less is the standard.**

A design system written *for AI agents*, not humans reading docs, not a component
library. Rules, constraints, and anti-patterns an agent loads into context and
follows when it designs or builds UI.

- **Core canon** (`core/`): the opinionated rulebook, framework-agnostic
- **Skills** (`skills/`): installable entry points (core, review)
- **Platform packs** (`packs/`): thin platform layers that refine the canon (web)
- **Schema** (`schema/`): the token contract agents generate against
- **Validation**: machine-enforced compliance (ngCorex `--dry-run`, or any conforming validator)

## Why

AI output looks plausible and designs badly: token soup, decoration without
hierarchy, five fonts on one screen. The fix isn't more reference material:
agents can generate plausible values. The fix is **judgment encoded as
constraints** this system can enforce.

## Adopt (30 seconds)

```bash
# copy the core skill into your agent's skills directory
cp skills/minimal-core/SKILL.md ~/.<your-agent>/skills/
```

Then tell the agent: *design and build UI following the Minimal system.*

## Status

v0: canon draft in progress. Breaking changes expected until 1.0.

## License

MIT (code & schema). Spec text: CC-BY-4.0.
