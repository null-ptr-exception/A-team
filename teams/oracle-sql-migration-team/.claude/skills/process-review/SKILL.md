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
3. Check that feedback loops and human decisions are recorded.
4. Check that required artifacts exist.
5. Report findings with severity and remediation.

## Example

If production readiness is claimed before source-behavior tests are baselined, report a blocking process defect.
