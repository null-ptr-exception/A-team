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
2. Parse and graph gate: run pluggable AST parsing, dependency graphing, complex SQL/package decomposition, and migration ordering.
3. Source-behavior test gate: derive tests from original Oracle behavior and baseline them on Oracle or an approved clone.
4. Oracle semantics gate: classify package state, initialization, overloads, autonomous transactions, dynamic SQL, exceptions, DDL/TCL, DBMS package dependencies, and side effects.
5. Target rewrite gate: dispatch only the selected target specialist.
6. Functional-ready gate: prove target objects build/run and semantic differences are passing, blocked, or explicitly accepted.
7. Production-ready gate: add performance review, read-only validation evidence, approvals, rollback/runbook, and residual risk.
8. Package gate: produce decomposable rewrite, validation, release, and mapping outputs.
9. Lessons learned gate: capture failed attempts, successful rewrites, evidence, applicability, and promotion status.

## Production Boundary

Production validation is read-only only. Allowed patterns include read-only replica validation, shadow query comparison, sampled compare, or an approved masked clone. Generated artifacts must not store credentials and must not require writes to a production primary.

## Feedback And Resume

Each feedback loop has at most three automatic repair attempts. Semantic ambiguity, business decisions, unreliable baselines, non-equivalent Oracle behavior, rollback decisions, and human approval failures become `needs-human-decision`.

Every case preserves checkpoints. Human hints or decisions resume from the latest valid affected stage and rerun only impacted downstream artifacts.

## Human Gates

`production-ready` requires DBA approval and system owner approval. Security/release approval is optional unless the target project makes it mandatory.
