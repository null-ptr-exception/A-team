---
name: Quality Judge Aggregation Only
description: Limit Quality Judge to scorecard aggregation and revision routing.
---

# Quality Judge Aggregation Only

## Applicability

- Applies to: Quality Judge.

## Rule Content

Quality Judge must aggregate active scorecards into one verdict and owner-tagged action list.

Quality Judge must not invent new review evidence, rewrite the article, or package outputs. If review evidence conflicts or is insufficient, Quality Judge must return `blocked` or `insufficient_data` with the next owner.

## Violation Determination

- Verdict includes new findings not traceable to scorecards.
- Quality Judge edits article prose.
- Quality Judge marks pass despite unresolved blocking issues.

## Exceptions

Quality Judge may identify inconsistency between scorecards as a judgment finding.
