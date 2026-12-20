---
title: Format Mapping
team: oracle-sql-migration-team
requested_format: dual-format
canonical_format: codex-native
---

# Format Mapping

## Delivery Decision

Requested delivery format is `dual-format`. The canonical authored package is Codex-native:

- `AGENTS.md`
- `.codex/config.toml`
- `agents/**/*.toml`
- `.codex/rules/*.md`
- `.codex/skills/*/SKILL.md`
- `.agents/skills/*/SKILL.md`
- `.codex/docs/*.md`

Claude-compatible output is represented as export artifacts, mapping guidance, and sidecar metadata. It is not the canonical runtime.

## Export Status

Claude-compatible export has been generated under:

- `CLAUDE.md`
- `.claude/agents/**/*.md`
- `.claude/skills/*/SKILL.md`
- `.claude/rules/*.md`
- `.claude/docs/`
- `.claude/settings.intent.md`

The export is usable as a Claude-facing package, but Codex-native files remain the source of truth.

The 2026-06-17 execution-safeguards update is synced into the Claude export. New data inventory, conversion registry, source-name map, validation-plan, and destructive SQL approval instructions remain canonical in Codex-native files and are mirrored to Claude-compatible artifacts.

## Codex To Claude Mapping

| Codex artifact | Claude-compatible relation | Notes |
| --- | --- | --- |
| `AGENTS.md` | `CLAUDE.md` | Exported. |
| `.codex/config.toml` | `.claude/settings.intent.md` | Exported as intent because no direct one-to-one runtime mapping exists. |
| `agents/**/*.toml` | `.claude/agents/**/*.md` | Exported as Markdown agents; TOML runtime keys retained as frontmatter where useful. |
| `.agents/skills/*/SKILL.md` | `.claude/skills/*/SKILL.md` | Exported by direct copy. |
| `.codex/rules/*.md` | `.claude/rules/*.md` | Exported by direct copy. |
| `.codex/docs/*.md` | `.claude/docs/*.md` | Exported by direct copy plus export notes. |
| case execution safeguards | Claude agent/skill/rule text | Mirrored from Codex-native source; Codex paths remain authoritative. |

## Claude To Codex Mapping

| Claude concept | Codex target | Notes |
| --- | --- | --- |
| `CLAUDE.md` | `AGENTS.md` | Codex-native runtime contract must remain authoritative. |
| Claude skill frontmatter | `.agents/skills/*/SKILL.md` | Remove Claude-only fields in canonical Codex skills. |
| Claude tool allowlists | `.codex/config.toml` and agent instructions | No canonical `allowed-tools` field in this package. |
| Claude hooks | Optional Codex hooks or worklog rules | Hooks are not required for correctness. |

## Lossy Cases

- Codex multi-agent registry has no direct Claude file equivalent.
- Checkpointed resume and lesson promotion governance may need manual Claude orchestration.
- Read-only production validation boundaries must remain explicit after conversion.
- Trino feasibility constraints must not be weakened during export.
- Destructive SQL approval and validation-plan review are process gates, not runtime hooks; Claude orchestration must enforce them through agent instructions and review artifacts.

## Round-Trip Notes

- Keep file names stable.
- Treat Codex-native files as canonical during round trips.
- Add Claude-only frontmatter only to exported compatibility artifacts.
- Preserve `format-mapping.manifest.yaml` when generating downstream conversions.
- Keep `migration-execution-safeguards`, `execution-safety-gates`, and open-input updates synchronized across Codex and Claude exports.
