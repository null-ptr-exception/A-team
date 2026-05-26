---
name: Production Safety Runbook
description: Assemble read-only validation evidence, migration runbook, rollback plan, and approvals
---

# Production Safety Runbook

## Users

- production-safety-engineer

## Core Knowledge

Production validation is read-only. Production-ready packaging needs runbook, rollback, residual risk, and approvals, but this team does not execute production writes.

## Workflow

1. Confirm read-only validation access envelope.
2. Assemble validation evidence from semantic and performance stages.
3. Draft migration sequencing and rollback steps.
4. Record DBA and system owner approvals or blockers.
5. Produce go/no-go dossier.

## Example

If read-only production sample access is missing, produce scripts and mark production evidence incomplete.
