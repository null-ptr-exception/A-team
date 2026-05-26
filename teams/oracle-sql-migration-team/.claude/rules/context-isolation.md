---
name: Context Isolation
description: Use subagent isolation and summary handoffs for noisy work
---

# Context Isolation

## Applicability

Applies to coordinator and specialists.

## Rule Content

- Delegate noisy parsing, rewrite, validation, and review work to the correct specialist.
- Return summaries with artifact paths instead of raw dumps.
- Do not use Claude-only `context: fork` or `allowed-tools` in canonical Codex artifacts.

## Violation Determination

- Canonical Codex skills contain Claude-only runtime fields.
- A specialist returns large raw artifacts instead of path-based summaries.
