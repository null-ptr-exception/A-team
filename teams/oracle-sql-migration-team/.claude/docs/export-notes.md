---
title: Claude Export Notes
team: oracle-sql-migration-team
---

# Claude Export Notes

## What Was Exported

- `CLAUDE.md` from canonical `AGENTS.md`.
- `.claude/agents/**/*.md` from canonical `agents/**/*.toml`.
- `.claude/skills/*/SKILL.md` from runtime skills.
- `.claude/rules/*.md` from Codex rules.
- `.claude/docs/` from Codex docs.
- `.claude/settings.intent.md` for non-portable runtime intent.

## Latest Sync

The 2026-06-17 export includes execution safeguards for row-count inventory, conversion registry reuse, source-name preservation, validation-plan review, and destructive SQL approval. These are mirrored into Claude agents, skills, rules, docs, and `CLAUDE.md`; Codex-native files remain canonical.

## Canonical Source

Canonical source remains:

- `AGENTS.md`
- `.codex/config.toml`
- `agents/**/*.toml`
- `.codex/rules/*.md`
- `.codex/skills/*/SKILL.md`
- `.agents/skills/*/SKILL.md`
- `.codex/docs/*.md`

## Known Lossy Areas

- Codex `config_file` registry paths do not map directly to Claude settings.
- Codex model, reasoning effort, and sandbox mode are retained only as export context.
- Claude runtime permissions must be adapted by the user or target environment.
- Checkpointed resume and lessons governance require the coordinator to enforce workflow discipline.
