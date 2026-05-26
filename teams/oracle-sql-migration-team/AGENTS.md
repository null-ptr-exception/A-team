---
title: Oracle SQL Migration Team Runtime
team: oracle-sql-migration-team
format: codex-native
requested_delivery: dual-format
---

# Oracle SQL Migration Team

## Objective

Design and execute a multi-agent workflow for migrating Oracle database objects to one selected primary target per case: PostgreSQL, Trino, or MariaDB.

Codex-native artifacts are canonical. Claude-compatible output is represented through mapping documents and sidecars, not as the source of truth.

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

## Execution Model

Execution mode is `multi-agent`.

The coordinator is `migration-coordinator`. It owns intake, dispatch, gate ordering, follow-up, and final synthesis. It does not rewrite SQL, fabricate validation evidence, or approve production readiness.

Each migration case selects one primary target. Target engine and exact version are required before a case can be marked `production-ready`. Missing version downgrades the case to feasibility or preliminary output.

## Readiness States

- `feasibility-only`: version, parser coverage, target support, or human decisions are missing.
- `functional-ready`: source parse, dependency graph, decomposition, source-behavior tests, Oracle baseline, target rewrite, and semantic validation are complete enough to run.
- `production-ready`: functional readiness plus performance review, read-only production validation evidence, migration/rollback/runbook completeness, DBA approval, system owner approval, and residual-risk report.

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

`production-ready` requires:

- DBA approval
- system owner approval

Security/release approval is optional unless a target project makes it mandatory.

## Runtime Notes

Use this package from the team root. `.codex/config.toml` registers all agents through project-local `../agents/...` paths resolved relative to `.codex/`.

Do not modify `.claude/` unless a later task explicitly asks for a Claude conversion export.
