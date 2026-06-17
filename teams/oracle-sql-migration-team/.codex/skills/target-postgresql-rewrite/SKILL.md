---
name: Target PostgreSQL Rewrite
description: Rewrite Oracle database objects to PostgreSQL with explicit semantic gaps
---

# Target PostgreSQL Rewrite

## Users

- postgresql-rewrite-specialist

## Core Knowledge

PostgreSQL supports procedures and PL/pgSQL, but it is not an Oracle package runtime. Package state, autonomous transactions, transaction control, exception behavior, and `search_path` risks require explicit design.

PostgreSQL rewrite must reuse already converted objects when the case conversion registry marks them deployed or approved for the selected version. Known Oracle table and column names must be preserved unless a rename decision is recorded.

## Workflow

1. Read Oracle semantics profile and decomposition plan.
2. Read `coordination/conversion-registry.md` and `analysis/oracle/source-name-map.md`.
3. Confirm PostgreSQL version and extension policy.
4. Reuse registry-approved target objects, or record why reuse is unsafe.
5. Rewrite only supported units while preserving known source names.
6. Place DROP, DELETE, TRUNCATE, destructive ALTER, or irreversible cleanup SQL only in `destructive-statements-needing-approval.sql`.
7. Record redesign, emulation, unsupported constructs, registry updates, and accepted-risk candidates.
8. Return artifacts for semantic validation.

## Example

Map a package facade to schema-qualified functions only when state, initialization, and transaction semantics are documented.

If `customer_id` already exists in Oracle, do not rewrite it as `id` just because it is idiomatic PostgreSQL. Record a rename request and wait for approval.
