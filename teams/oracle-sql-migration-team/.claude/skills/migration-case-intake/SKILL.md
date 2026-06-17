---
name: Migration Case Intake
description: Collect and validate per-case inputs before starting Oracle migration work
---

# Migration Case Intake

## Users

- migration-coordinator
- production-safety-engineer
- runtime-package-integrator

## Core Knowledge

Every case must declare source bundle, scope, target engine, target version, allowed extensions, readiness target, production validation access envelope, rollback model, and human approval owners.

Missing target version, rollback model, or approved read-only validation source prevents `production-ready`.

Every case should also declare whether source and target row-count access is available, whether target objects already exist, and who can approve destructive SQL. Missing row-count or target-object visibility does not block feasibility work, but it blocks validation execution and `production-ready` claims.

## Workflow

1. Create `cases/{case-id}/coordination/intake.md`.
2. Record target engine and exact version.
3. Create or update `cases/{case-id}/coordination/data-inventory.md` with Oracle row-count source, target row-count source, expected tables, and unresolved access gaps.
4. Create or update `cases/{case-id}/coordination/conversion-registry.md` with known source objects, already converted target objects, target version, artifact paths, and reuse status.
5. Copy unresolved items from `.codex/docs/open-input-register.md`.
6. Choose readiness target: `feasibility-only`, `functional-ready`, or `production-ready`.
7. Downgrade readiness when required inputs are missing.

## Example

If target is `mariadb` and no version is provided, mark the case `feasibility-only` and request exact version plus `sql_mode`.

If target is `postgresql` and an existing target schema already contains `billing_pkg.calculate_tax`, record that object in `conversion-registry.md` and require the PostgreSQL specialist to reuse or justify replacing it before rewriting.
