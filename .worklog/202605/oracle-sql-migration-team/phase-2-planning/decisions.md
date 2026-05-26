---
title: Oracle SQL Migration Team Phase 2 Decisions
phase: planning
status: complete
---

# Decisions

## Preflight

### Knowns

- Confirmed Phase 1 requirements and role set are available in the discovery worklog.
- Phase 1 audit final remediation status is `PASS`.
- Requested delivery format is `dual-format`; Codex-native remains canonical.

### Unknowns

- Whether external skills can be reused for SQL parsing, migration testing, or lessons curation.
- Exact skill/rule split for the generated team.

### Plan

- Dispatch `skill-planner` with upstream worklog paths instead of duplicating full context.
- Require `External Skills Discovery` and `Search Summary` in the planning output.
- Ensure output includes skills, rules, AGENTS allocation, format delivery plan, and agent-skill-rule mapping.

### Risks

- Planner misses mandatory external skill discovery.
- Planner overfits to current known tools instead of using pluggable adapters.
- Planner treats Phase 1 open inputs as resolved.

## Pre-Dispatch Notes

### Skill Planner

- Must produce the Phase 2 skills/rules plan for the confirmed multi-agent migration team.
- Correct owner because Phase 2 requires reusable capability planning, external skill discovery, rule allocation, and mapping-retention decisions.
- Ready context: Phase 1 worklog paths, open-input register, target feasibility matrix, and audit remediation.
- Return checks: output must include `External Skills Discovery`, `Search Summary`, skills/rules plan, AGENTS vs rules allocation, format delivery plan, and agent-skill-rule mapping table.

## Planning Result

- Phase 2 planning was completed locally after the delegated Skill Planner hit a usage limit.
- Planning artifact: `.worklog/202605/oracle-sql-migration-team/phase-2-planning/skills-and-rules-plan.md`.
- Decision: create custom migration-domain skills; reuse local process/generation skills; use external SQL/parser/migration tooling as optional references/adapters only.
- Decision: enforce team-level rules for read-only production boundary, target-version gate, Trino feasibility, source-behavior tests before production validation, feedback loops, checkpoint resume, lessons governance, dual-format canonicality, open-input defaults, and artifact ownership.
- Decision: allocate broad workflow and execution norms to `AGENTS.md`; allocate hard constraints and violation checks to `.codex/rules/`.

## Audit Result

- Phase 2 audit verdict: `PASS`.
- Audit artifact: `.worklog/202605/oracle-sql-migration-team/phase-2-planning/audit.md`.
- Generation is unblocked.
