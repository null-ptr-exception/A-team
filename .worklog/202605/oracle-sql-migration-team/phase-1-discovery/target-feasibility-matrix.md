---
title: Oracle SQL Migration Team Target Feasibility Matrix
phase: discovery
status: active
---

# Object-Type By Target Feasibility Matrix

Each migration case selects one primary target. This matrix is a planning contract, not a guarantee that every object in a category is automatically portable.

| Oracle object / workload | PostgreSQL | MariaDB | Trino |
| --- | --- | --- | --- |
| Tables and basic DDL | Supported with type/default/constraint review | Supported with type/default/constraint review | Connector-dependent DDL only; usually not a full DB migration target |
| Indexes and constraints | Supported with rewrite and planner review | Supported with rewrite and engine review | Not a general index/constraint migration target |
| Views and set-based SQL | Supported with dialect rewrite | Supported with dialect rewrite | `sql-only-to-trino`, connector-aware |
| Materialized views | Requires redesign or target-specific equivalent | Requires redesign or target-specific equivalent | Requires redesign; usually externalized |
| Sequences / synonyms | Supported with redesign/mapping review | Supported with compatibility review | Requires redesign/offload |
| Stored procedures / functions | Partial procedural target; package semantics need redesign/emulation | Closer procedural target, version and `sql_mode` sensitive | `requires-redesign`; not a procedure/package target |
| Packages | No one-to-one package object; redesign/emulation required | Possible only where version/mode supports required constructs | `requires-redesign` or `unsafe-for-auto-migration` |
| Triggers | Supported with behavior and transaction review | Supported with behavior review | Requires redesign/offload |
| Dynamic SQL inside routines | Supported with review; planning/security risks | Supported with review; mode/version risks | Usually redesign/offload |
| Autonomous transactions / session package state | Requires redesign or accepted risk | Requires compatibility review; still risk-bearing | `unsafe-for-auto-migration` |

## Feasibility Labels

- `portable-to-postgresql`: can be rewritten to PostgreSQL with documented assumptions.
- `portable-to-mariadb`: can be rewritten to MariaDB with documented version and `sql_mode` assumptions.
- `sql-only-to-trino`: set-based SQL/query workload only, with connector constraints.
- `requires-redesign`: no safe direct translation; needs architecture or workflow decision.
- `unsafe-for-auto-migration`: do not auto-rewrite; human decision required.
