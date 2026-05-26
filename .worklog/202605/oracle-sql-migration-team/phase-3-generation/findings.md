---
title: Oracle SQL Migration Team Phase 3 Findings
phase: generation
---

# Findings

- Generated package is self-contained under `teams/oracle-sql-migration-team/`.
- Runtime config uses project-local `.codex/config.toml` with `../agents/...` paths.
- Canonical output is Codex-native; dual-format mapping docs and manifest are present.
- Skills are mirrored under `.codex/skills/` and `.agents/skills/`.
- Rules include required portable process rules and migration-specific hard constraints.
- Agent TOML files include runtime keys and role-specific completion contracts.
- Validation confirmed 11 TOML agents parse, registry paths resolve, 14 mirrored skills match, 14 rules exist, and no generated `.claude/` runtime directory exists.
