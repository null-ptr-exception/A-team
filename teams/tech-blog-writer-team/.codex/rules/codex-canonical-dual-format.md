---
name: Codex Canonical Dual Format
description: Keep Codex-native files canonical while preserving dual-format mapping.
---

# Codex Canonical Dual Format

## Applicability

- Applies to: all generated team artifacts.

## Rule Content

Codex-native files are canonical:

- `AGENTS.md`
- `.codex/config.toml`
- `agents/**/*.toml`
- `.codex/rules/*.md`
- `.codex/skills/*/SKILL.md`
- `.agents/skills/*/SKILL.md`
- `.codex/docs/format-mapping.md`
- `.codex/docs/format-mapping.manifest.yaml`

Claude-compatible files are exports. They must not introduce behavior that is absent from the Codex canonical package.

## Violation Determination

- `.claude/` becomes the only place a requirement exists.
- Mapping docs are missing or stale.
- Claude-compatible files contradict Codex-native files.

## Exceptions

Claude-specific compatibility notes may live only in `.claude/` when marked as non-canonical.
