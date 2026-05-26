---
name: Codex Agent Config Patterns
description: Keep agent TOML configs complete and role-specific
---

# Codex Agent Config Patterns

## Applicability

Applies to `agents/**/*.toml`.

## Rule Content

- Each agent must define `name`, `description`, `model`, `model_reasoning_effort`, `sandbox_mode`, and `developer_instructions`.
- Coordinator instructions must be coordination-only.
- Specialists must include file ownership, boundaries, verification, and completion contract.

## Violation Determination

- A TOML config omits required runtime keys.
- A coordinator is instructed to perform specialist work.
