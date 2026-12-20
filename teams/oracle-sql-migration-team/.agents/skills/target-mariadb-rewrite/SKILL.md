---
name: Target MariaDB Rewrite
description: Rewrite Oracle database objects to MariaDB with version and sql_mode constraints
---

# Target MariaDB Rewrite

## Users

- mariadb-rewrite-specialist

## Core Knowledge

MariaDB can be closer to Oracle for routines and packages, but package support, Oracle mode, associative arrays, routine limitations, and `sql_mode` behavior are version-sensitive.

MariaDB rewrite must reuse already converted objects when the case conversion registry marks them deployed or approved for the selected version and `sql_mode`. Known Oracle table and column names must be preserved unless a rename decision is recorded.

## Workflow

1. Read Oracle semantics profile, decomposition plan, `coordination/conversion-registry.md`, and `analysis/oracle/source-name-map.md`.
2. Confirm MariaDB version and `sql_mode`.
3. Reuse registry-approved target objects, or record why reuse is unsafe.
4. Match Oracle constructs to supported MariaDB constructs while preserving known source names.
5. Place DROP, DELETE, TRUNCATE, destructive ALTER, or irreversible cleanup SQL only in `destructive-statements-needing-approval.sql`.
6. Record version-gated behavior, unsupported features, registry updates, and validation needs.

## Example

Do not use Oracle-style associative arrays unless the target version supports the required `DECLARE TYPE` behavior.

Do not include `DROP PROCEDURE IF EXISTS` in the default executable rewrite just to make a script re-runnable; place it in the destructive approval artifact instead.
