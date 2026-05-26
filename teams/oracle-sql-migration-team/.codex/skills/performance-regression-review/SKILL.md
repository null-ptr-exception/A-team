---
name: Performance Regression Review
description: Review performance after functional readiness and prepare tuning or accepted-risk evidence
---

# Performance Regression Review

## Users

- performance-regression-reviewer

## Core Knowledge

Performance review does not block initial functional validation. It is a production-ready gate after target objects build, run, and have semantic validation evidence.

## Workflow

1. Capture or read Oracle baseline.
2. Inspect target plan/statistics with engine-specific tooling.
3. Compare against threshold or open-input default.
4. Recommend tuning or classify residual risk.
5. Escalate accepted-risk decisions to DBA and system owner.

## Example

A semantic pass with a severe plan regression remains `functional-ready` until tuning or accepted-risk approval is complete.
