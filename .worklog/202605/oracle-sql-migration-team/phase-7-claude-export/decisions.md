---
title: Oracle SQL Migration Team Claude Export Decisions
phase: claude-export
status: complete
---

# Decisions

## Export Decisions

- Generated `CLAUDE.md` from canonical `AGENTS.md` intent.
- Generated `.claude/agents/**/*.md` from canonical `agents/**/*.toml`.
- Copied runtime skills to `.claude/skills/`.
- Copied rules to `.claude/rules/`.
- Copied docs to `.claude/docs/` and added `export-notes.md`.
- Generated `.claude/settings.intent.md` instead of `.claude/settings.json`.
- Updated Codex mapping docs to record generated export status.

## Safety Notes

- Codex-native remains canonical.
- Claude export must not weaken read-only production validation, Trino feasibility limits, target-version gate, source-behavior tests, feedback/checkpoint rules, or lessons governance.

## Validation Result

- Claude export validation: `PASS`.
- No missing agent mappings.
- No `.claude/settings.json` was generated.
