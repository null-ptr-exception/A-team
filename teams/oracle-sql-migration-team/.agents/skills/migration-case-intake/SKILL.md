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

## Workflow

1. Create `cases/{case-id}/coordination/intake.md`.
2. Record target engine and exact version.
3. Copy unresolved items from `.codex/docs/open-input-register.md`.
4. Choose readiness target: `feasibility-only`, `functional-ready`, or `production-ready`.
5. Downgrade readiness when required inputs are missing.

## Example

If target is `mariadb` and no version is provided, mark the case `feasibility-only` and request exact version plus `sql_mode`.
