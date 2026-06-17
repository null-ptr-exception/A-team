---
name: Parser Graph Decomposition
description: Parse Oracle sources, build dependency graphs, and split complex SQL or packages into migration units
---

# Parser Graph Decomposition

## Users

- oracle-parser-graph-analyst
- target rewrite specialists
- semantic-validation-engineer

## Core Knowledge

Parsing is pluggable. ANTLR, Tree-sitter, SQLFluff, database metadata queries, or custom tools can be used as adapters, but no single adapter is mandatory. Parser failure prevents `production-ready`.

## Workflow

1. Produce `ast-parse-report.md`.
2. Produce `parser-failure-report.md` when any core source cannot be parsed.
3. Produce `dependency-graph.*` for tables, views, packages, procedures, functions, triggers, sequences, and synonyms.
4. Produce `source-name-map.md` with original Oracle object, routine, parameter, table, and column names. Separate confirmed names from inferred names and record that renames require human approval.
5. Produce `decomposition-plan.md` with unit boundaries for CTEs, subqueries, DML, public package APIs, private helpers, dynamic SQL, cursor loops, and exception/transaction blocks.
6. Produce `migration-order.md` from dependency graph and side-effect risk.

## Example

If a package uses session state and dynamic SQL, split public entry points from private helpers and mark dynamic SQL blocks as validation-critical units.

If a procedure writes `employees.emp_id`, record `employees.emp_id` in `source-name-map.md`; do not let target rewrite invent `employee_id` unless a rename decision is recorded.
