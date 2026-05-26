---
name: Dual Format Canonicality
description: Keep Codex-native output canonical while preserving Claude-compatible mapping
---

# Dual Format Canonicality

## Applicability

Applies to packaging, docs, skills, and runtime config.

## Rule Content

- Codex-native files are the source of truth.
- Claude-compatible artifacts are mapping or export sidecars unless explicitly requested as a conversion task.
- `.claude/` must not be required for this team to run.
- Mapping docs must record lossy conversions and manual conversion needs.

## Violation Determination

- Canonical behavior exists only in a Claude-compatible artifact.
- `.codex/docs/format-mapping.md` or manifest is missing.
