---
name: Codex Runtime Config
description: Keep the generated team project-local and Codex-native
---

# Codex Runtime Config

## Applicability

Applies to runtime configuration and packaging.

## Rule Content

- Use `.codex/config.toml` as the project-local runtime switch.
- Resolve agent `config_file` paths relative to `.codex/`.
- Register agents with `../agents/...` paths.
- Do not require changes to `~/.codex/config.toml`.

## Violation Determination

- Agent paths resolve from the wrong directory.
- Runtime setup requires global user config.
