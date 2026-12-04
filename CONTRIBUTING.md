# Contributing to Minimal

Thanks for your interest in contributing. This is a design system *for AI
agents* — which shapes what contributions make sense.

## What this project is (and isn't)

- **It is:** an opinionated rulebook (the canon), an anti-pattern catalog, and
  skills that make agents follow and enforce them.
- **It is not:** a component library, a token generator, or reference
  documentation. Pull requests that add component specs or "more content" will
  likely be declined. The bar for additions is high on purpose — **less is the
  standard**, including for this repo.

## Ways to contribute

1. **Canon rules** — refine or challenge rules in `core/DESIGN.md`. Every rule
   must be testable: an agent or validator can check it. If a rule can't be
   checked, it's decoration and doesn't belong.
2. **Anti-patterns** — add entries to `core/ANTI-PATTERNS.md` in the existing
   format: **smell → cause → fix**. Include a real example you've seen.
3. **Skills** — improve `skills/minimal-core` and `skills/minimal-review`.
4. **Schema** — changes to `schema/tokens.schema.json` must stay compatible
   with the ngCorex token format and stay *small* (the schema is a constraint,
   not a catalog).
5. **Ecosystem** — platform packs (web, SwiftUI, …), validators, or adapters.
   These may live in this repo as directories or as separate repos; open an
   issue first.

## Process

1. Open an issue before large changes ("would a rule about X make sense?").
2. Keep pull requests minimal — one rule change, one anti-pattern, one skill
   fix per PR where practical.
3. For canon changes, show before/after with a concrete UI example: what gets
   better in AI output if this change lands.
4. All text follows the repo's own taste: cut words, no marketing voice.

## Breaking changes

The canon is versioned. Until 1.0, breaking changes are allowed and expected —
they'll be noted in release notes. After 1.0, MUST rules change only with a
major version bump.

## License

By contributing you agree your contributions are dual-licensed: code and
schema under MIT, specification text under CC-BY-4.0.
