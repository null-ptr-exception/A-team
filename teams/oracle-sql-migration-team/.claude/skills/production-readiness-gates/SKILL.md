---
name: Production Readiness Gates
description: Apply feasibility-only, functional-ready, and production-ready gate criteria
---

# Production Readiness Gates

## Users

- migration-coordinator
- semantic-validation-engineer
- performance-regression-reviewer
- production-safety-engineer

## Core Knowledge

Performance review happens after functional readiness. `production-ready` requires performance review, read-only production evidence, rollback/runbook, DBA approval, and system owner approval.

## Workflow

1. Mark `feasibility-only` when required inputs or support are missing.
2. Mark `functional-ready` only after parse, graph, source behavior tests, rewrite, and semantic validation are sufficient.
3. Mark `production-ready` only after performance, read-only validation, approvals, rollback, and residual risk are complete.

## Example

A target rewrite that builds and passes semantic tests but lacks read-only production evidence is `functional-ready`, not `production-ready`.
