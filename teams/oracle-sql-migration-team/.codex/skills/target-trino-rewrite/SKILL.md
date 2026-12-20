---
name: Target Trino Rewrite
description: Rewrite SQL-only Oracle workloads to Trino and reject procedural targets
---

# Target Trino Rewrite

## Users

- trino-rewrite-specialist

## Core Knowledge

Trino is a query engine target. It is not a general Oracle procedure, package, trigger, autonomous transaction, or package-state target.

Trino rewrite must reuse already converted SQL/view artifacts when the case conversion registry marks them usable for the selected version and connector constraints. Known Oracle table and column names must be preserved unless a rename decision is recorded.

## Workflow

1. Read Oracle analysis, target feasibility labels, `coordination/conversion-registry.md`, and `analysis/oracle/source-name-map.md`.
2. Confirm Trino version and connector constraints.
3. Reuse registry-approved SQL/view artifacts, or record why reuse is unsafe.
4. Accept only set-based SQL, views, and analytical workloads that fit connector capabilities while preserving known source names.
5. Mark procedural/package workloads `requires-redesign` or `unsafe-for-auto-migration`.
6. Place DROP, DELETE, TRUNCATE, destructive ALTER, or irreversible cleanup SQL only in `destructive-statements-needing-approval.sql`.
7. Document connector assumptions, registry updates, and validation limits.

## Example

Rewrite a reporting view query to Trino SQL; route a package with cursor loops and commits to redesign.
