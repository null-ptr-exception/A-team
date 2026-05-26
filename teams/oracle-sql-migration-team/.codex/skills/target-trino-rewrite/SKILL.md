---
name: Target Trino Rewrite
description: Rewrite SQL-only Oracle workloads to Trino and reject procedural targets
---

# Target Trino Rewrite

## Users

- trino-rewrite-specialist

## Core Knowledge

Trino is a query engine target. It is not a general Oracle procedure, package, trigger, autonomous transaction, or package-state target.

## Workflow

1. Confirm Trino version and connector constraints.
2. Accept only set-based SQL, views, and analytical workloads that fit connector capabilities.
3. Mark procedural/package workloads `requires-redesign` or `unsafe-for-auto-migration`.
4. Document connector assumptions and validation limits.

## Example

Rewrite a reporting view query to Trino SQL; route a package with cursor loops and commits to redesign.
