---
name: Target PostgreSQL Rewrite
description: Rewrite Oracle database objects to PostgreSQL with explicit semantic gaps
---

# Target PostgreSQL Rewrite

## Users

- postgresql-rewrite-specialist

## Core Knowledge

PostgreSQL supports procedures and PL/pgSQL, but it is not an Oracle package runtime. Package state, autonomous transactions, transaction control, exception behavior, and `search_path` risks require explicit design.

## Workflow

1. Read Oracle semantics profile and decomposition plan.
2. Confirm PostgreSQL version and extension policy.
3. Rewrite only supported units.
4. Record redesign, emulation, unsupported constructs, and accepted-risk candidates.
5. Return artifacts for semantic validation.

## Example

Map a package facade to schema-qualified functions only when state, initialization, and transaction semantics are documented.
