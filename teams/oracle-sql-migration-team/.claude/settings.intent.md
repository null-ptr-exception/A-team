---
title: Claude Settings Intent
team: oracle-sql-migration-team
source: .codex/config.toml
---

# Claude Settings Intent

This file captures runtime intent from the Codex config. It is not a required settings file.

## Runtime Intent

- Multi-agent workflow expected.
- Coordinator-first usage: start with `migration-coordinator`.
- Agents should read `CLAUDE.md` first.
- Skills are available under `.claude/skills/`.
- Rules are available under `.claude/rules/`.

## Safety Intent

- Allow reading and writing inside the target project and case artifact directories.
- Do not grant production database write permissions through settings.
- Do not store credentials in settings or generated artifacts.
- Keep hooks optional; correctness must not depend on hooks.

## Round-Trip Notes

Codex runtime metadata from `.codex/config.toml` and `agents/**/*.toml` has no direct one-to-one Claude settings equivalent. Preserve `.codex/` as canonical when round-tripping.
