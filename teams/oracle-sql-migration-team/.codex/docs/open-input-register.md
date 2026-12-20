---
title: Open Input Register
team: oracle-sql-migration-team
---

# Open Input Register

## Semantic Drift Thresholds

- Needed per case: exception text/codes, null ordering, casting, date arithmetic, sequence behavior, transaction timing, rounding, collation, timezone.
- Safe default: no semantic drift accepted unless recorded as `accepted-risk` by system owner and DBA where database behavior is involved.
- Missing impact: case cannot be marked `production-ready`.

## Production Validation Access Envelope

- Confirmed boundary: read-only only.
- Needed per case: approved read-only replica, masked clone, shadow query stream, sampled compare, or approved source.
- Safe default: no direct production primary access and no stored credentials in artifacts.
- Missing impact: produce scripts and plan, but mark production validation evidence incomplete.

## Rollback / Cutover Model And SLO

- Needed per case: cutover model, rollback owner, rollback time objective, data repair policy, approval workflow.
- Safe default: generate scripts and runbook only; do not execute cutover.
- Missing impact: package may reach `functional-ready`, not `production-ready`.

## Target Version And Extension Policy

- Needed per case: exact engine version, allowed extensions, compatibility layers, connector constraints, MariaDB `sql_mode`.
- Safe default: assume no optional extension or compatibility layer.
- Missing impact: feasibility/preliminary output only.

## Data Inventory And Row Counts

- Needed per case: source row-count access, selected-target row-count access, table/object list, count SQL, expected row-count tolerance, and mismatch owner.
- Safe default: create `coordination/data-inventory.md` with unavailable counts and keep validation in `plan-only` until access or an approved exception is recorded.
- Missing impact: validation execution and `production-ready` are blocked.

## Existing Target Object Inventory

- Needed per case: target schema/object inventory, already converted object list, target version, deployment status, artifact path, and reuse decision.
- Safe default: create `coordination/conversion-registry.md` with status `unknown`; rewrite specialists must not claim no duplicate rewrite occurred.
- Missing impact: target rewrite can proceed only as draft and must mark conversion reuse as unknown.

## Source Name Preservation

- Needed per case: `analysis/oracle/source-name-map.md` with confirmed and inferred table, column, routine, and parameter names.
- Safe default: preserve every known source name. Proposed renames require `needs-human-decision`.
- Missing impact: target rewrite is blocked or draft-only when source names are unclear.

## Validation Plan Review

- Needed per case: validation-plan reviewer, review status, required data patterns, seed or fixture requirements, and explicit approval before validation SQL execution.
- Safe default: produce `validation/semantic/validation-plan.md` and `validation-prerequisites.md`; do not execute validation SQL.
- Missing impact: semantic validation remains `plan-only`, `needs-human-decision`, or `blocked`.

## Destructive SQL Approval

- Needed per case: approver for DROP, DELETE, TRUNCATE, destructive ALTER, and irreversible cleanup/data-repair SQL.
- Safe default: keep destructive SQL out of default executable scripts and place proposed statements in `destructive-statements-needing-approval.sql`.
- Missing impact: destructive SQL must not be executed or packaged as a default migration step.
