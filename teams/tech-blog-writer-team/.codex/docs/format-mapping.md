---
title: Format Mapping
team: tech-blog-writer-team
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

Claude-compatible output is an export surface. Codex-native files remain the source of truth.

## Export Status

Claude-compatible export artifacts are generated under:

- `CLAUDE.md`
- `.claude/agents/**/*.md`
- `.claude/skills/*/SKILL.md`
- `.claude/rules/*.md`
- `.claude/docs/`
- `.claude/settings.intent.md`

## Codex To Claude Mapping

| Codex artifact | Claude-compatible relation | Notes |
| --- | --- | --- |
| `AGENTS.md` | `CLAUDE.md` | Adapted root runtime contract. |
| `.codex/config.toml` | `.claude/settings.intent.md` | Runtime intent only; no direct one-to-one settings mapping. |
| `agents/**/*.toml` | `.claude/agents/**/*.md` | Agent prompts exported from `developer_instructions`; TOML runtime metadata is lossy. |
| `.agents/skills/*/SKILL.md` | `.claude/skills/*/SKILL.md` | Mostly direct copy; Codex-native files remain canonical. |
| `.codex/rules/*.md` | `.claude/rules/*.md` | Mostly direct copy with runtime terminology reviewed. |
| `.codex/docs/*.md` | `.claude/docs/*.md` | Documentation export. |

## Claude To Codex Mapping

| Claude concept | Codex target | Notes |
| --- | --- | --- |
| `CLAUDE.md` | `AGENTS.md` | Codex-native runtime contract remains authoritative. |
| `.claude/agents/**/*.md` | `agents/**/*.toml` plus `.codex/config.toml` | Convert prompt body into `developer_instructions`; restore registry paths as `../agents/...`. |
| Claude skill frontmatter | `.agents/skills/*/SKILL.md` and `.codex/skills/*/SKILL.md` | Remove Claude-only fields from canonical Codex skills. |
| Claude settings or hooks | `.codex/config.toml`, optional hooks, or rules | Hooks are not required for correctness. |

## Lossy Cases

- Codex agent TOML runtime keys have no exact Claude Markdown equivalent.
- `review_only` default dual-review behavior must remain explicit during export.
- Publication Packager ownership of Gamma prompt/import text, deck content, and `.pptx` must remain rule-backed.
- English article output is a writer-owned localization stage; Claude export must not collapse it into publication packaging.
- The `slides` skill is a Codex runtime skill; Claude export should describe the intent and fallback behavior.
- `.pptx` fallback policy must not be weakened into optional prose.

## Round-Trip Notes

- Treat Codex-native files as canonical during round trips.
- Preserve stable file names and agent ids.
- Keep `.codex/config.toml` registry paths relative to `.codex/`.
- Add Claude-only frontmatter only to exported compatibility artifacts.
- Preserve `format-mapping.manifest.yaml` when generating downstream conversions.
