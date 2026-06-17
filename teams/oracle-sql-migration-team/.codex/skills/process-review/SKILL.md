---
name: Process Review
description: Audit handoffs, gate discipline, and artifact completeness without judging SQL correctness
---

# Process Review

## Users

- process-reviewer

## Core Knowledge

The process reviewer audits workflow quality, not deliverable correctness. Findings must cite artifacts or missing artifacts.

## Workflow

1. Check gate sequence.
2. Check role ownership and handoffs.
3. Check that `data-inventory.md`, `conversion-registry.md`, `source-name-map.md`, `validation-plan.md`, and `validation-prerequisites.md` exist when their gates have been reached.
4. Check that destructive SQL approvals are recorded before any DROP, DELETE, TRUNCATE, destructive ALTER, or irreversible cleanup SQL is executable.
5. Check that feedback loops and human decisions are recorded.
6. Check that required artifacts exist.
7. Report findings with severity and remediation.

## Example

If production readiness is claimed before source-behavior tests are baselined, report a blocking process defect.

If `rewrite.sql` contains executable `DROP FUNCTION` but no approval artifact exists, report a blocking process defect and assign remediation to the rewrite specialist and coordinator.
