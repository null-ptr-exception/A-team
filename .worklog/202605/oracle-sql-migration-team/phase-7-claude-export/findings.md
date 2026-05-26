---
title: Oracle SQL Migration Team Claude Export Findings
phase: claude-export
---

# Findings

- User explicitly requested actual Claude version generation.
- Claude-compatible export should live inside the generated team, not the repository root `.claude/`.
- Codex-native remains canonical; Claude artifacts are export artifacts.
- Claude agent Markdown files can preserve role contract, boundaries, and completion contract from Codex TOML developer instructions.
- Codex runtime settings have no direct Claude one-to-one mapping, so a `settings.intent.md` sidecar is safer than a generated `settings.json`.
- Validation found 11 Claude agents matching 11 Codex agent TOML files.
- `.claude/skills/` matches `.agents/skills/`.
- `.claude/rules/` matches `.codex/rules/`.
- Claude export includes `CLAUDE.md`, `.claude/settings.intent.md`, 14 skills, 14 rules, and 5 docs.
