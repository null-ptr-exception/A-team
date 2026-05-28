---
phase: 2
label: planning
team: tech-blog-writer-team
---

# Decisions

## P1: Enter Phase 2 Planning

- Decision: Start Phase 2 Planning after Phase 1 re-audit returned `PASS_WITH_NOTES`.
- Rationale: Phase 1 requirements, role design, route matrix, handoff contracts, and carry-forward constraints are documented.
- Evidence: Phase 1 `audit.md`, `role-design.md`, and `decisions.md`.
- Downstream Impact: Dispatch Skill Planner and require external skills discovery before Generation.

## P2: Reuse `slides` For Actual `.pptx` Output

- Decision: Reuse the installed `slides` skill as the direct runtime skill for Publication Packager whenever the requested target includes an actual `.pptx` artifact.
- Rationale: It is the only available skill that already matches the confirmed editable `.pptx` requirement and includes validation guidance.
- Evidence: `/root/.codex/skills/slides/SKILL.md`, Phase 1 D13 and D15, Phase 2 `skills-plan.md`.
- Downstream Impact: Generation should wire `slides` into Publication Packager rather than inventing a second deck-generation method.

## P3: Keep The Core Workflow Skills Custom

- Decision: Implement custom shared skills for `route-control-and-handoffs`, `aws-style-technical-blog-standard`, and `shared-review-scorecard`, plus custom specialized skills for briefing, drafting, technical review, editorial review, verdict aggregation, publication packaging/presentation adaptation, and process retrospective.
- Rationale: No installed or public skill covers the required combination of AWS-like developer-blog positioning, shared scorecard output, route-control rules, and publication-package scope without major mismatch.
- Evidence: Phase 2 external skills discovery in `skills-plan.md`, Phase 1 D9, D10, D14, D15, and `role-design.md`.
- Downstream Impact: Generation should author these as team-local skills under both `.codex/skills/` and `.agents/skills/`.

## P4: Allocate High-Level Norms To `AGENTS.md` And Enforceable Constraints To Rules

- Decision: Put route and output overviews, house style summary, scorecard shape, dual-format note, and deck-fallback summary into `AGENTS.md`, while keeping route control, scorecard schema, output minimums, reviewer defaults, ownership boundaries, and fallback behavior as named `.codex/rules/`.
- Rationale: Shared operator guidance belongs in the root contract, but the non-negotiable workflow and ownership constraints need explicit rule files.
- Evidence: `.codex/agents/planning/skill-planner.md`, `.codex/rules/codex-native-output.md`, `.codex/rules/codex-runtime-config.md`, and Phase 2 `skills-plan.md`.
- Downstream Impact: Rule Writer and Agent Writer should not bury critical route or packaging behavior inside prose-only agent prompts.

## P5: Preserve Codex-Canonical Dual-Format Delivery

- Decision: Plan the generated team as a Codex-native canonical package with `agents/` registry files, `.codex/config.toml` registrations, and retained format-mapping artifacts for future Claude compatibility.
- Rationale: Dual-format was confirmed in Phase 1, but the runtime contract requires Codex-native canonical output.
- Evidence: Phase 1 D3 and D16, `.codex/docs/claude-to-codex-mapping.md`, `.codex/rules/codex-native-output.md`, and Phase 2 `skills-plan.md`.
- Downstream Impact: Generation must include the multi-agent registry and mapping artifacts and must not treat `.claude/` as the authored runtime surface.

## P6: Phase 2 Audit Notes Remediated In Plan

- Decision: Treat `slides` as the only direct runtime skill reuse; keep `blog-writing-guide` as reference/adaptation input only.
- Decision: Allocate `codex-canonical-dual-format` and `multi-agent-registry-and-file-ownership` as team-local rule files.
- Decision: Extend the mapping table so Quality Judge and Publication Packager preserve audience-level metadata, and Process Reviewer has an explicit scorecard-schema rule basis.
- Rationale: Phase 2 Decision Auditor returned `PASS_WITH_NOTES` and identified these three documentation gaps as required Generation constraints.
- Evidence: Phase 2 `audit.md` and patched `skills-plan.md`.
- Downstream Impact: Phase 3 Generation must implement the remediated plan rather than the pre-audit wording.
