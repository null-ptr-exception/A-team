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

Claude-compatible output is represented as mapping guidance and sidecar metadata. It is not the canonical runtime.

## Codex To Claude Mapping

| Codex artifact | Claude-compatible relation | Notes |
| --- | --- | --- |
| `AGENTS.md` | `CLAUDE.md` candidate | Manual conversion required for Claude-specific runtime language. |
| `.codex/config.toml` | Claude settings intent | No direct one-to-one mapping for project-local Codex multi-agent registry. |
| `agents/**/*.toml` | Claude agents or prompts | TOML runtime keys are Codex-specific. Developer instructions can be adapted. |
| `.agents/skills/*/SKILL.md` | Claude skills | Canonical skill content is portable, but Claude-only frontmatter must be added only in export. |
| `.codex/rules/*.md` | Claude project instructions or skills | Rule intent is portable; enforcement surface differs. |
| `.codex/docs/*.md` | Documentation sidecars | Portable as-is. |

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

## Round-Trip Notes

- Keep file names stable.
- Treat Codex-native files as canonical during round trips.
- Add Claude-only frontmatter only to exported compatibility artifacts.
- Preserve `format-mapping.manifest.yaml` when generating downstream conversions.
