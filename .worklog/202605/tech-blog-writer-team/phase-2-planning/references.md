---
phase: 2
label: planning
team: tech-blog-writer-team
---

# References

## Upstream Phase 1 Worklog

- `.worklog/202605/tech-blog-writer-team/phase-1-discovery/references.md`
- `.worklog/202605/tech-blog-writer-team/phase-1-discovery/findings.md`
- `.worklog/202605/tech-blog-writer-team/phase-1-discovery/decisions.md`
- `.worklog/202605/tech-blog-writer-team/phase-1-discovery/role-design.md`
- `.worklog/202605/tech-blog-writer-team/phase-1-discovery/audit.md`

## Planning Inputs

- Confirmed format: `dual-format`, Codex-native canonical with conversion-ready mapping.
- Confirmed execution mode: `multi-agent`.
- Confirmed role map: Workflow Coordinator, Brief Strategist, Technical Writer, Technical Reviewer, Editorial & Audience Reviewer, Quality Judge, Publication Packager, Process Reviewer.
- Confirmed routes: `from_idea`, `from_brief`, `from_draft`, `review_only`, `presentation_only`.
- Confirmed scorecard: shared 1-5 scorecard with blocking issues, non-blocking suggestions, evidence, revision instructions, confidence, and level fit.
- Confirmed output targets: publication package, Gamma prompt/import text, deck content, `.pptx` artifact with fallback.

## Applicable Project References

- `.codex/agents/planning/skill-planner.md`
- `.agents/skills/skill-discovery/SKILL.md`
- `.agents/skills/prompt-patterns/SKILL.md`
- `.agents/skills/md-generation-standard/SKILL.md`
- `.codex/docs/claude-to-codex-mapping.md`
- `.codex/rules/codex-native-output.md`
- `.codex/rules/codex-runtime-config.md`
- `.codex/rules/context-isolation.md`
- `.codex/rules/reviewer-mandate.md`

## Preflight

- Knowns: confirmed Phase 1 requirements, role map, route matrix, handoff contracts, output targets, and audit constraints.
- Unknowns: reusable external skills, required custom skill set, required rules, and conversion-risk notes.
- Plan: dispatch Skill Planner to perform capability extraction, external skill discovery, skill/rule planning, and agent-skill-rule mapping.
- Risks: duplicated skills, weak route-control rules, unverified external skill reuse, and dual-format leakage into Codex-native canonical files.
