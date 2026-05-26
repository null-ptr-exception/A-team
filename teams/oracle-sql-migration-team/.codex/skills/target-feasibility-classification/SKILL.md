---
name: Target Feasibility Classification
description: Classify Oracle objects against PostgreSQL, Trino, and MariaDB feasibility boundaries
---

# Target Feasibility Classification

## Users

- migration-coordinator
- oracle-parser-graph-analyst
- target rewrite specialists

## Core Knowledge

Each object must receive a feasibility label before rewrite: `portable-to-postgresql`, `portable-to-mariadb`, `sql-only-to-trino`, `requires-redesign`, or `unsafe-for-auto-migration`.

Trino is not a stored procedure, trigger, package, autonomous transaction, or package-state target.

## Workflow

1. Read `.codex/docs/target-feasibility-matrix.md`.
2. Classify every object and workload.
3. Record rationale and target/version assumptions.
4. Escalate `requires-redesign` and `unsafe-for-auto-migration` to the coordinator.

## Example

An Oracle package with mutable package globals is `requires-redesign` for PostgreSQL, version-dependent for MariaDB, and `unsafe-for-auto-migration` for Trino.
