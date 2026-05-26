---
title: Oracle SQL Migration Team README
team: oracle-sql-migration-team
---

# Oracle SQL Migration Team

This team helps migrate Oracle database objects to one selected target per case: PostgreSQL, Trino, or MariaDB.

Codex-native files are the source of truth. Claude-compatible files are exported under `.claude/`.

## What This Team Handles

First-version scope:

- schema and DDL
- tables, indexes, constraints
- views and materialized views
- sequences and synonyms
- procedures, functions, packages, and triggers
- migration scripts, rollback scripts, and runbooks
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
- automatic promotion of single-case lessons into global rules

## Start With Codex

Use this folder as the project root or copy the package contents into a target project root.

Primary entry files:

- `AGENTS.md`
- `.codex/config.toml`
- `agents/migration-coordinator.toml`

Start with `migration-coordinator`. Example prompt:

```text
Start a migration case.

case_id: billing_pkg_pg_v1
source: Oracle package, DDL, and view files are under ./oracle-src/
target_engine: postgresql
target_version: 16
readiness_target: functional-ready first, then production-ready
production_validation: read-only replica and sampled compare only
scope: DB migration scope

DBA approver: <name or team>
system owner: <name or team>
```

The coordinator should run intake, dispatch `oracle-parser-graph-analyst`, then dispatch exactly one target rewrite specialist.

## Start With Claude

Claude-compatible export files are under:

- `CLAUDE.md`
- `.claude/agents/`
- `.claude/skills/`
- `.claude/rules/`
- `.claude/docs/`

Start with `.claude/agents/migration-coordinator.md`.

Use the same migration case prompt format as Codex. The Claude export is usable as a compatibility package, but Codex-native files remain canonical.

## Required Case Inputs

Minimum inputs:

- `case_id`
- Oracle source location
- target engine: `postgresql`, `trino`, or `mariadb`
- target version
- readiness target: `feasibility-only`, `functional-ready`, or `production-ready`
- migration scope
- approved read-only production-adjacent validation source, if production-ready is requested
- DBA approver, if production-ready is requested
- system owner, if production-ready is requested

Optional but strongly recommended:

- semantic drift thresholds
- allowed extensions or compatibility layers
- rollback owner and rollback time objective
- cutover model
- security/release approver

## Readiness States

`feasibility-only`:

Use when target version, parser coverage, target support, validation access, or human decisions are missing. Output is assessment and preliminary guidance only.

`functional-ready`:

Requires parse/graph/decomposition, source-behavior tests, Oracle baseline, target rewrite, target execution, and semantic diff status.

`production-ready`:

Requires functional-ready plus performance review, read-only production validation evidence, migration/rollback/runbook, DBA approval, system owner approval, and residual-risk report.

## Workflow

1. Intake gate: collect case inputs and open-input defaults.
2. Parse and graph gate: parse Oracle source, build dependency graph, decompose complex SQL/packages, define migration order.
3. Source-behavior test gate: generate tests from Oracle behavior and capture Oracle baseline.
4. Oracle semantics gate: classify package state, transactions, exceptions, dynamic SQL, dependencies, and side effects.
5. Target rewrite gate: run one selected target specialist.
6. Functional-ready gate: prove target objects build/run and semantic differences are passing, blocked, or accepted.
7. Production-ready gate: review performance, read-only validation evidence, approvals, rollback/runbook, and residual risk.
8. Package gate: assemble rewrite-only, validation-only, and deployment package outputs.
9. Lessons learned gate: record failures, fixes, evidence, and applicability.

## Target Rules

PostgreSQL:

- Partial procedural target.
- Oracle package behavior usually needs redesign or emulation.
- Watch `search_path`, transaction control, exception behavior, and package state.

MariaDB:

- Closer procedural target, but version and `sql_mode` matter.
- Oracle mode does not remove semantic review.
- Package support and associative arrays are version-sensitive.

Trino:

- SQL-only/set-based target.
- Not a stored procedure, package, trigger, autonomous transaction, or package-state target.
- Procedural workloads must become `requires-redesign` or `unsafe-for-auto-migration`.

## Feedback And Resume

Each feedback loop allows at most three automatic repair attempts.

Use `needs-human-decision` immediately for semantic ambiguity, business-rule decisions, unreliable baselines, rollback data repair, production validation uncertainty, or approval rejection.

The team preserves checkpoints. Human hints should resume from the latest affected checkpoint and rerun only impacted downstream artifacts.

## Output Layout Per Case

Expected case artifact layout:

```text
cases/{case-id}/
  coordination/
  analysis/oracle/
  targets/{engine}/rewrite/
  validation/semantic/
  validation/performance/
  release/
  package/
  mappings/
  knowledge/
  process-review/
```

## Important Docs

- `.codex/docs/open-input-register.md`
- `.codex/docs/target-feasibility-matrix.md`
- `.codex/docs/format-mapping.md`
- `.claude/docs/export-notes.md`

## Safety Defaults

- No production writes.
- No credentials in generated artifacts.
- No production-ready status without target version.
- No production-ready status without source-behavior baseline.
- No production-ready status without DBA and system owner approval.
- No Trino procedural/package migration without redesign decision.
