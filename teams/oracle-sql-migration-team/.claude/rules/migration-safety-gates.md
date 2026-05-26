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
- Trino supports `sql-only-to-trino` workloads only; procedures, packages, triggers, autonomous transaction patterns, and package state require redesign or human decision.
- Source-behavior tests and Oracle baselines must precede production-adjacent validation.
- Parser failure prevents `production-ready` unless resolved or explicitly accepted by the required human owners.
- `production-ready` requires DBA and system owner approval.

## Violation Determination

- A case uses production writes during validation.
- A case reaches `production-ready` with missing version, missing baseline, missing read-only validation evidence, or missing approval.
- Trino is assigned procedural/package rewrite ownership.
