---
phase: 5
label: review
team: tech-blog-writer-team
---

# References

## Generated Team

- `teams/tech-blog-writer-team/AGENTS.md`
- `teams/tech-blog-writer-team/.codex/config.toml`
- `teams/tech-blog-writer-team/agents/`
- `teams/tech-blog-writer-team/.codex/rules/`
- `teams/tech-blog-writer-team/.codex/skills/`
- `teams/tech-blog-writer-team/.agents/skills/`
- `teams/tech-blog-writer-team/.codex/docs/`
- `teams/tech-blog-writer-team/CLAUDE.md`
- `teams/tech-blog-writer-team/.claude/`

## Validation Inputs

- `.agents/skills/quality-validation/SKILL.md`
- `.agents/skills/md-generation-standard/SKILL.md`
- Phase 1 role design and audit.
- Phase 2 skills plan and audit.
- Phase 3 generation audit.

## Commands

- `rtk python3 -c ...` parsed `.codex/config.toml`, parsed all agent TOML files, and verified registry paths resolve.
- `rtk diff -rq teams/tech-blog-writer-team/.codex/skills teams/tech-blog-writer-team/.agents/skills` verified skill mirrors.
- `rtk rg ...` checked counts and forbidden Claude-only fields.
- `rtk python3 -c ...` verified referenced skill and rule paths resolve.
