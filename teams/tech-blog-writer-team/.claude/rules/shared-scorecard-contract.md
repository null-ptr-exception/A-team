---
name: Shared Scorecard Contract
description: Require every review and judgment handoff to use the shared scorecard schema.
---

# Shared Scorecard Contract

## Applicability

- Applies to: Technical Reviewer, Editorial & Audience Reviewer, Quality Judge, Workflow Coordinator, and Process Reviewer.

## Rule Content

Every active reviewer must emit:

- `score`: 1-5 for relevant dimensions
- `blocking_issues`
- `non_blocking_suggestions`
- `evidence`
- `revision_instructions`
- `confidence`
- `level_fit`

Quality Judge must aggregate active scorecards into a single verdict: `pass`, `revise`, `blocked`, or `insufficient_data`.

Process Reviewer must verify whether active scorecards followed the schema. It must not perform content QA while doing this audit.

## Violation Determination

- A reviewer omits any required scorecard field.
- Blocking issues are mixed into non-blocking suggestions.
- Quality Judge creates a verdict without referencing active scorecards.
- Process Reviewer audits article correctness instead of scorecard process compliance.

## Exceptions

For `presentation_only`, scorecards are not required unless review was explicitly requested.
