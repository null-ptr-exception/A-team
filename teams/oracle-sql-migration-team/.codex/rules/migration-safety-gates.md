---
name: Migration Safety Gates
description: Enforce target, test, validation, and production-readiness safety constraints
---

# Migration Safety Gates

## Applicability

Applies to every migration case.

## Rule Content

- Production validation is read-only only.
- Target engine and version are required for `production-ready`.
- Source and selected-target row-count inventory must be recorded before validation execution when both data sources are available. Missing inventory keeps validation in `plan-only` or `blocked`.
- Existing converted target objects must be checked through `cases/{case-id}/coordination/conversion-registry.md` before rewrite. Rewriting a deployed or approved target object requires a recorded replacement decision.
- Known Oracle table, column, routine, and parameter names must be preserved unless a rename decision is recorded in `source-name-map.md` or a downstream decision artifact.
- Validation SQL must be planned in `validation/semantic/validation-plan.md` and reviewed before execution. Required data patterns and seed data must be recorded in `validation-prerequisites.md`.
- DROP, DELETE, TRUNCATE, destructive ALTER, and irreversible cleanup/data-repair SQL require explicit approval before execution. Without approval, such statements must be isolated in `destructive-statements-needing-approval.sql` or a non-executable approval artifact.
- Trino supports `sql-only-to-trino` workloads only; procedures, packages, triggers, autonomous transaction patterns, and package state require redesign or human decision.
- Source-behavior tests and Oracle baselines must precede production-adjacent validation.
- Parser failure prevents `production-ready` unless resolved or explicitly accepted by the required human owners.
- `production-ready` requires DBA and system owner approval.

## Violation Determination

- A case uses production writes during validation.
- A case executes validation SQL before `validation-plan.md` is reviewed.
- A rewrite script contains executable destructive SQL without a recorded approval.
- A rewrite renames a known source column without a recorded decision.
- A target specialist rewrites an object marked deployed or approved in the conversion registry without a replacement decision.
- A case reaches `production-ready` with missing version, missing baseline, missing read-only validation evidence, or missing approval.
- Trino is assigned procedural/package rewrite ownership.
