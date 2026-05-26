---
title: Target Feasibility Matrix
team: oracle-sql-migration-team
---

# Target Feasibility Matrix

| Oracle object / workload | PostgreSQL | MariaDB | Trino |
| --- | --- | --- | --- |
| Tables and basic DDL | Supported with type/default/constraint review | Supported with type/default/constraint review | Connector-dependent DDL only |
| Indexes and constraints | Supported with planner review | Supported with engine review | Not a general index/constraint target |
| Views and set-based SQL | Supported with dialect rewrite | Supported with dialect rewrite | `sql-only-to-trino`, connector-aware |
| Materialized views | Requires target-specific equivalent | Requires target-specific equivalent | Requires redesign |
| Sequences / synonyms | Supported with redesign/mapping review | Supported with compatibility review | Requires redesign/offload |
| Procedures / functions | Partial procedural target; packages need redesign | Version and `sql_mode` sensitive | `requires-redesign` |
| Packages | No one-to-one package object | Possible only where version/mode supports constructs | `requires-redesign` or `unsafe-for-auto-migration` |
| Triggers | Supported with behavior/transaction review | Supported with behavior review | Requires redesign/offload |
| Dynamic SQL in routines | Supported with review | Supported with review | Usually redesign/offload |
| Autonomous transactions / package state | Requires redesign or accepted risk | Requires compatibility review | `unsafe-for-auto-migration` |

## Labels

- `portable-to-postgresql`
- `portable-to-mariadb`
- `sql-only-to-trino`
- `requires-redesign`
- `unsafe-for-auto-migration`
