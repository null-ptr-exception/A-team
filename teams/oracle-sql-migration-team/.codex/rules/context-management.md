---
name: Context Management
description: Keep agent handoffs small, evidence-backed, and resumable
---

# Context Management

## Applicability

Applies to all agents.

## Rule Content

- Pass artifact paths and summaries instead of raw dumps.
- Keep each response scoped to status, key findings, changed artifacts, blockers, and next owner.
- Use checkpoints to resume work rather than replaying the entire case context.

## Violation Determination

- A specialist returns unstructured raw output without status.
- A handoff omits artifact paths needed by the next owner.
- A restart discards valid prior checkpoints.
