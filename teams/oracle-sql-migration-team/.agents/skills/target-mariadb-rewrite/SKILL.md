---
name: Target MariaDB Rewrite
description: Rewrite Oracle database objects to MariaDB with version and sql_mode constraints
---

# Target MariaDB Rewrite

## Users

- mariadb-rewrite-specialist

## Core Knowledge

MariaDB can be closer to Oracle for routines and packages, but package support, Oracle mode, associative arrays, routine limitations, and `sql_mode` behavior are version-sensitive.

## Workflow

1. Confirm MariaDB version and `sql_mode`.
2. Match Oracle constructs to supported MariaDB constructs.
3. Record version-gated behavior and unsupported features.
4. Preserve routine creation assumptions and validation needs.

## Example

Do not use Oracle-style associative arrays unless the target version supports the required `DECLARE TYPE` behavior.
