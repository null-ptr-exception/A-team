# Tech Blog Writer Team

This generated team designs, drafts, reviews, revises, packages, and repurposes AWS-like technical blog articles.

Use the Codex-native package as the source of truth:

- `AGENTS.md`
- `.codex/config.toml`
- `agents/**/*.toml`
- `.codex/rules/`
- `.codex/skills/`
- `.agents/skills/`

Claude-compatible files under `CLAUDE.md` and `.claude/` are export artifacts for the requested dual-format delivery.

## Supported Routes

- `from_idea`
- `from_brief`
- `from_draft`
- `review_only`
- `presentation_only`

## Output Targets

- final Markdown article
- publication package
- Gamma prompt/import text
- deck content
- `.pptx` deck artifact when tooling is available

If `.pptx` generation fails or is unavailable, the team returns deck content, Gamma prompt/import text, and an explicit fallback note.
