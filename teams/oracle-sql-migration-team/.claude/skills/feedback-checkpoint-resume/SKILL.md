---
name: Feedback Checkpoint Resume
description: Manage bounded feedback loops and incremental resume from migration checkpoints
---

# Feedback Checkpoint Resume

## Users

- all agents

## Core Knowledge

Each loop has at most three automatic repair attempts. Human hints resume from the latest affected checkpoint; they do not force a full restart.

## Workflow

1. Classify failure as `auto-fixable`, `needs-human-decision`, `blocked`, or `accepted-risk`.
2. For auto-fixable issues, record attempt number, change, evidence, and result.
3. Stop after three failed attempts and report blocker plus required owner.
4. After human input, identify affected checkpoint and rerun impacted downstream artifacts only.

## Example

If a synonym points to the wrong schema, update the dependency graph checkpoint and rerun affected rewrite and validation artifacts.
