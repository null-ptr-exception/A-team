---
title: Oracle SQL Migration Team Runtime
team: oracle-sql-migration-team
format: claude-compatible-export
canonical_source: AGENTS.md
---

# Oracle SQL Migration Team

## Export Status

This is the Claude-compatible export of the Codex-native team. The canonical source remains `AGENTS.md`, `.codex/`, `agents/`, and `.agents/skills/`.

Use `.codex/docs/format-mapping.md` and `.codex/docs/format-mapping.manifest.yaml` for round-trip mapping. Claude files under `.claude/` are compatibility artifacts.

## Objective

Run a multi-agent workflow for migrating Oracle database objects to one selected primary target per case: PostgreSQL, Trino, or MariaDB.

## Scope

First-version scope:

- schema and DDL
- tables, indexes, constraints
- views and materialized views
- sequences and synonyms
- procedures, functions, packages, and triggers
- migration scripts, rollback scripts, runbooks
- source-behavior tests, semantic diffs, validation reports
- read-only production-adjacent validation evidence

Optional future scope:

- scheduler jobs
- ETL SQL
- batch SQL orchestration

Out of scope:

- application code rewrites
- production writes during validation
- treating Trino as a stored procedure or package target
- automatic promotion of lessons into rewrite rules

## Agent Model

Use the `migration-coordinator` agent first. It coordinates all work and dispatches specialists. It does not rewrite SQL, fabricate validation evidence, or approve production readiness.

Available Claude-compatible agents:

- `.claude/agents/migration-coordinator.md`
- `.claude/agents/governance/process-reviewer.md`
- `.claude/agents/source/oracle-parser-graph-analyst.md`
- `.claude/agents/targets/postgresql-rewrite-specialist.md`
- `.claude/agents/targets/trino-rewrite-specialist.md`
- `.claude/agents/targets/mariadb-rewrite-specialist.md`
- `.claude/agents/validation/semantic-validation-engineer.md`
- `.claude/agents/validation/performance-regression-reviewer.md`
- `.claude/agents/release/production-safety-engineer.md`
- `.claude/agents/packaging/runtime-package-integrator.md`
- `.claude/agents/knowledge/migration-knowledge-curator.md`

## Required Gates

1. Intake gate: collect source bundle, scope, target engine, target version, open inputs, and desired readiness.
2. Data inventory and conversion registry gate: record source/target row-count access, expected tables, existing converted target objects, and reuse decisions.
3. Parse and graph gate: run pluggable AST parsing, dependency graphing, source-name mapping, complex SQL/package decomposition, and migration ordering.
4. Source-behavior test planning gate: generate `validation-plan.md` and `validation-prerequisites.md` for human review before validation SQL execution.
5. Source-behavior test gate: derive tests from original Oracle behavior and baseline them on Oracle or an approved clone after plan review.
6. Oracle semantics gate: classify package state, initialization, overloads, autonomous transactions, dynamic SQL, exceptions, DDL/TCL, DBMS package dependencies, and side effects.
7. Target rewrite gate: dispatch only the selected target specialist. The specialist must check the conversion registry, preserve source names, and isolate unapproved destructive SQL.
8. Functional-ready gate: prove target objects build/run and semantic differences are passing, blocked, or explicitly accepted.
9. Production-ready gate: add performance review, read-only validation evidence, approvals, rollback/runbook, and residual risk.
10. Package gate: produce decomposable rewrite, validation, release, and mapping outputs.
11. Lessons learned gate: capture failed attempts, successful rewrites, evidence, applicability, and promotion status.

## Production Boundary

Production validation is read-only only. Allowed patterns include read-only replica validation, shadow query comparison, sampled compare, or an approved masked clone. Generated artifacts must not store credentials and must not require writes to a production primary.

DELETE, DROP, TRUNCATE, destructive ALTER, and irreversible data-repair statements are not allowed in default executable migration or validation scripts unless explicit approval is recorded. Proposed destructive SQL must be isolated in a review artifact and treated as `needs-human-decision` until approved.

## Execution Safeguards

Every case must maintain these reviewable artifacts when the related gate is reached:

- `cases/{case-id}/coordination/data-inventory.md`
- `cases/{case-id}/coordination/conversion-registry.md`
- `cases/{case-id}/analysis/oracle/source-name-map.md`
- `cases/{case-id}/validation/semantic/validation-plan.md`
- `cases/{case-id}/validation/semantic/validation-prerequisites.md`
- `cases/{case-id}/validation/semantic/row-count-reconciliation.md` when validation runs
- `cases/{case-id}/targets/{engine}/rewrite/destructive-statements-needing-approval.sql` when destructive SQL is proposed

If source and target data access are both available, compare row counts before validation execution and record mismatches. If a target object has already been converted and is marked usable in the conversion registry, reuse it or record why replacement is safer. Known Oracle table and column names must remain stable unless a rename decision is recorded.

## Feedback And Resume

Each feedback loop has at most three automatic repair attempts. Semantic ambiguity, business decisions, unreliable baselines, non-equivalent Oracle behavior, rollback decisions, and human approval failures become `needs-human-decision`.

Every case preserves checkpoints. Human hints or decisions resume from the latest valid affected stage and rerun only impacted downstream artifacts.

## Human Gates

`production-ready` requires DBA approval and system owner approval. Security/release approval is optional unless the target project makes it mandatory.
