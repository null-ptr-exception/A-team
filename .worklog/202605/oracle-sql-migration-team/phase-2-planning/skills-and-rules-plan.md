---
title: Skills and Rules Plan - oracle-sql-migration-team
phase: planning
status: draft
---

# Skills and Rules Plan: oracle-sql-migration-team

## External Skills Discovery

### Search Summary

- Sources searched: local `.agents/skills/`, local `.codex/skills/`, root installed skills, official/tooling documentation via web search.
- Total candidates found: 13 local skills inspected; 8 external reference sources reviewed.
- Recommended for reuse: 3 local skills.
- Reference materials: 6 external tooling/documentation sources.
- Discarded: generic security/frontend/deploy/slides/image skills, because they do not target database migration workflow design.

### Recommended External Skills

#### Prompt Patterns (Score: 4.2)

- Source: `.agents/skills/prompt-patterns/SKILL.md`.
- Relevance: high for agent, skill, rule, completion-contract, and uncertainty-protocol structure.
- Quality: high; already Codex-native and aligned with this repository.
- Freshness: current local project skill.
- Adoption: high in A-Team generation playbooks.
- Integration: reuse directly as generation guidance.
- Target agents: rule writer, skill writer, agent writer, migration coordinator.

#### MD Generation Standard (Score: 4.0)

- Source: `.agents/skills/md-generation-standard/SKILL.md`.
- Relevance: high for generated markdown frontmatter, path style, and structure.
- Quality: high; concrete frontmatter and path rules.
- Freshness: current local project skill.
- Adoption: high for generated team artifacts.
- Integration: reuse directly during generation and validation.
- Target agents: rule writer, skill writer, agent writer.

#### Quality Validation (Score: 3.8)

- Source: `.agents/skills/quality-validation/SKILL.md`.
- Relevance: high for generated package validation.
- Quality: high; defines structural, content, reference, and logical checks.
- Freshness: current local project skill.
- Adoption: high for A-Team review.
- Integration: reuse during Phase 5 review.
- Target agents: team architect, process reviewer.

### Reference Materials

#### SQLFluff Dialects (Score: 3.1)

- Source: SQLFluff dialect docs.
- Useful content: multi-dialect linting/parsing reference includes Oracle SQL, PostgreSQL, Trino, and MariaDB dialect labels.
- Target capability: optional linting/formatting adapter and dialect capability checks.
- Classification: reference only; not a complete migration or PL/SQL package semantic engine.

#### Ora2Pg (Score: 3.0)

- Source: Ora2Pg docs.
- Useful content: Oracle-to-PostgreSQL schema/code migration reference and optional adapter candidate.
- Target capability: PostgreSQL rewrite reference and migration assessment.
- Classification: reference only; target-specific and not suitable as canonical team behavior.

#### AWS Schema Conversion Tool (Score: 2.8)

- Source: AWS SCT docs.
- Useful content: schema conversion assessment and cross-engine conversion framing.
- Target capability: optional assessment adapter and report vocabulary.
- Classification: reference only; cloud/vendor-specific and not authoritative for all targets.

#### AWS DMS Validation (Score: 3.0)

- Source: AWS DMS validation docs.
- Useful content: migration data validation, validation-only workflows, validation metrics.
- Target capability: read-only validation evidence and data comparison planning.
- Classification: reference only; generated team must remain vendor-neutral.

#### ANTLR grammars-v4 PL/SQL (Score: 2.9)

- Source: ANTLR grammars-v4 and PL/SQL grammar overview.
- Useful content: parser adapter candidate for Oracle SQL/PLSQL grammar.
- Target capability: AST parser adapter and parser-failure fallback design.
- Classification: reference only; grammar coverage must be tested per case.

#### Tree-sitter (Score: 2.7)

- Source: Tree-sitter docs.
- Useful content: parser error-node handling and incremental parse model.
- Target capability: parser adapter design and parse-failure reporting.
- Classification: reference only; no official Oracle PL/SQL grammar is selected as canonical.

## Skills

### migration-case-intake (Shared)

- Description: Collect case inputs, open inputs, target engine/version, scope, and readiness target.
- Origin: custom from Phase 1 requirements.
- Users: migration-coordinator, production-safety-engineer, runtime-package-integrator.
- Core content: intake checklist, open-input register, feasibility-only downgrade, target-version gate, human approval capture.

### parser-graph-decomposition (Shared)

- Description: Parse Oracle source, build dependency graphs, decompose complex SQL/packages, and define migration order.
- Origin: custom, informed by ANTLR and Tree-sitter references.
- Users: oracle-parser-graph-analyst, target rewrite specialists, semantic-validation-engineer.
- Core content: pluggable parser adapter contract, parse-failure fallback, dependency graph schema, decomposition plan, unit rewrite boundaries.

### target-feasibility-classification (Shared)

- Description: Classify object-by-target portability and enforce Trino restrictions.
- Origin: custom from discovery feasibility matrix.
- Users: migration-coordinator, oracle-parser-graph-analyst, target rewrite specialists.
- Core content: feasibility labels, object-type matrix, `requires-redesign`, `unsafe-for-auto-migration`, human decision triggers.

### source-behavior-testing (Shared)

- Description: Generate tests from Oracle source behavior before production-adjacent validation.
- Origin: custom, informed by migration validation references.
- Users: semantic-validation-engineer, oracle-parser-graph-analyst, target rewrite specialists.
- Core content: Oracle baseline tests, target test adaptation, result/output/side-effect/exception comparison, fixture governance.

### feedback-checkpoint-resume (Shared)

- Description: Manage per-loop retries, human-decision escalation, and checkpointed incremental resume.
- Origin: custom from confirmed V3 requirements.
- Users: all agents.
- Core content: max three auto-fix attempts per loop, `needs-human-decision`, `blocked`, `accepted-risk`, checkpoint invalidation, downstream rerun rules.

### production-readiness-gates (Shared)

- Description: Separate feasibility-only, functional-ready, and production-ready states.
- Origin: custom from confirmed discovery.
- Users: migration-coordinator, semantic-validation-engineer, performance-regression-reviewer, production-safety-engineer.
- Core content: readiness criteria, gate evidence, performance placement, DBA/system owner approvals.

### migration-lessons-curation (Shared)

- Description: Capture case lessons, failed attempts, validated patterns, and promotion states.
- Origin: custom, informed by local Continuous Learning V2.
- Users: migration-knowledge-curator, process-reviewer, migration-coordinator.
- Core content: observed/validated/promoted/deprecated states, evidence requirements, known-failure catalog, promotion safeguards.

### dual-format-packaging (Shared)

- Description: Package Codex-native artifacts with Claude-compatible mapping and sidecars.
- Origin: custom from Codex-native output rules.
- Users: runtime-package-integrator, migration-coordinator, process-reviewer.
- Core content: canonical Codex package, mapping docs, manifest, lossy conversion notes, no `.claude/` runtime dependency.

### target-postgresql-rewrite (Specialized)

- Description: Rewrite Oracle DB objects to PostgreSQL with explicit semantic gaps.
- Users: postgresql-rewrite-specialist.
- Core content: schema/function/procedure mapping, package redesign, transaction/search_path risk, unsupported list.

### target-trino-rewrite (Specialized)

- Description: Rewrite only set-based/query workloads to Trino and reject procedural targets.
- Users: trino-rewrite-specialist.
- Core content: connector constraints, SQL-only classification, package/procedure rejection, offload/redesign handoff.

### target-mariadb-rewrite (Specialized)

- Description: Rewrite Oracle DB objects to MariaDB with version and `sql_mode` constraints.
- Users: mariadb-rewrite-specialist.
- Core content: Oracle mode, package support, routine limitations, version-gated constructs.

### performance-regression-review (Specialized)

- Description: Establish baselines, inspect target plans/statistics, and classify tuning needs after functional readiness.
- Users: performance-regression-reviewer.
- Core content: source baseline capture, target plan review, threshold handling, tuning loop, accepted-risk handoff.

### production-safety-runbook (Specialized)

- Description: Assemble migration/rollback/runbook and read-only production validation dossier.
- Users: production-safety-engineer.
- Core content: read-only access boundary, approval checklist, rollback completeness, residual risk, no production writes.

### process-review (Specialized)

- Description: Audit process completeness, handoffs, gate discipline, and file ownership.
- Users: process-reviewer.
- Core content: handoff audit, loop audit, artifact completeness, no deliverable correctness ownership.

## Rules

### Team-Level Rules

1. `read-only-production-boundary`: generated team must never require or perform production writes.
2. `target-version-gate`: production-ready output requires target engine and version.
3. `trino-feasibility-boundary`: Trino is SQL-only/set-based unless a human redesign decision exists.
4. `source-behavior-before-production`: source behavior tests and Oracle baseline must precede production-adjacent validation.
5. `feedback-loop-policy`: auto-fix loops are limited and human-decision triggers are mandatory.
6. `checkpointed-resume`: preserve checkpoints and rerun only impacted downstream artifacts after hints/decisions.
7. `lessons-promotion-governance`: lessons cannot become reusable rules without evidence-state promotion.
8. `dual-format-canonicality`: Codex-native is canonical; Claude-compatible output is mapping/sidecar, not runtime source of truth.
9. `open-input-safe-defaults`: missing per-case inputs must use safe defaults and block production-ready where necessary.
10. `artifact-ownership`: parallel work must use non-overlapping case artifact paths.

### Role-Level Rules

1. `coordinator-non-execution`: coordinator assigns and integrates; it does not rewrite SQL or fabricate validation.
2. `parser-failure-fallback`: parser failure prevents production-ready until resolved or accepted by a human owner.
3. `target-rewrite-boundaries`: only the selected target rewrite specialist may own target rewrite artifacts for a case.
4. `validation-evidence-contract`: semantic validation must include baseline, target run, diff, and accepted-risk records.
5. `production-gate-approval`: production-ready requires DBA and system owner decisions.

## AGENTS.md vs Rules Allocation

### Content for AGENTS.md

- Team objective, scope, exclusions, and optional/TODO extensions.
- Execution model and coordinator contract.
- Readiness model: feasibility-only, functional-ready, production-ready.
- Runtime prerequisites and self-contained package notes.
- Universal norms: read-only production boundary, target-version gate, source-behavior tests, feedback loops, checkpoint resume, lessons governance.
- Human approval expectations.

### Content for `.codex/rules/`

- Enforceable constraints listed in Team-Level Rules and Role-Level Rules.
- Portable process rules: worklog, context management, reasoning and self-critique, anti-sycophancy, prompt engineering patterns, Codex runtime config, Codex agent config patterns, context isolation.

## Format Delivery Plan

- Requested delivery format: `dual-format`.
- Canonical authored format: `codex-native`.
- Retained mapping artifacts: `.codex/docs/format-mapping.md`, `.codex/docs/format-mapping.manifest.yaml`.
- Claude compatibility: include compatibility notes and mapping entries; do not create canonical `.claude/` runtime files unless explicitly requested later.
- Lossy conversion risks: Codex project-local agent config, worklog rules, multi-agent registry, and checkpoint/lesson governance do not map one-to-one to Claude settings or hooks.

## Agent-Skill-Rule Mapping Table

| Agent | Skills | Origin | Rules |
| --- | --- | --- | --- |
| migration-coordinator | migration-case-intake, target-feasibility-classification, feedback-checkpoint-resume, production-readiness-gates, dual-format-packaging | custom/shared | coordinator-non-execution, target-version-gate, open-input-safe-defaults, artifact-ownership |
| process-reviewer | process-review, quality-validation, feedback-checkpoint-resume | custom + local reuse | artifact-ownership, feedback-loop-policy, dual-format-canonicality |
| oracle-parser-graph-analyst | parser-graph-decomposition, target-feasibility-classification, source-behavior-testing | custom + reference | parser-failure-fallback, trino-feasibility-boundary, checkpointed-resume |
| postgresql-rewrite-specialist | target-postgresql-rewrite, parser-graph-decomposition, feedback-checkpoint-resume | custom | target-rewrite-boundaries, validation-evidence-contract |
| trino-rewrite-specialist | target-trino-rewrite, target-feasibility-classification, feedback-checkpoint-resume | custom | trino-feasibility-boundary, target-rewrite-boundaries |
| mariadb-rewrite-specialist | target-mariadb-rewrite, parser-graph-decomposition, feedback-checkpoint-resume | custom | target-version-gate, target-rewrite-boundaries |
| semantic-validation-engineer | source-behavior-testing, feedback-checkpoint-resume, production-readiness-gates | custom | source-behavior-before-production, validation-evidence-contract |
| performance-regression-reviewer | performance-regression-review, feedback-checkpoint-resume, production-readiness-gates | custom | validation-evidence-contract, production-gate-approval |
| production-safety-engineer | production-safety-runbook, migration-case-intake, production-readiness-gates | custom | read-only-production-boundary, production-gate-approval, open-input-safe-defaults |
| runtime-package-integrator | dual-format-packaging, quality-validation, prompt-patterns | custom + local reuse | dual-format-canonicality, artifact-ownership |
| migration-knowledge-curator | migration-lessons-curation, continuous-learning-v2, feedback-checkpoint-resume | custom + local reference | lessons-promotion-governance, checkpointed-resume |

## First Likely Runtime Or Conversion Mismatch

- Risk: a planner or generated agent may treat Claude-compatible output as a second canonical runtime.
- Mitigation: put `dual-format-canonicality` in team-level rules and require mapping docs to mark Codex-native as source of truth.

## Planning Decision

- Create custom migration-domain skills because no installed skill covers Oracle SQL/PLSQL migration, target-specific rewrite, test harness generation, or production-readiness gates.
- Reuse local A-Team skills for prompt structure, markdown standard, quality validation, topology review, and learning method.
- Use external tooling/docs as reference/adapters only; do not bind generated team correctness to SQLFluff, Ora2Pg, AWS SCT, AWS DMS, ANTLR, or Tree-sitter.
