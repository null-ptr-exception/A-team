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

When Editorial & Audience Reviewer is active, the scorecard must also emit:

- `contextual_coherence`

When localized article output is evaluated, active reviewers must also emit:

- `localization_fidelity`
- `terminology_consistency`
- `native_register_fit` for English localized output

Quality Judge must aggregate active scorecards into a single verdict: `pass`, `revise`, `blocked`, or `insufficient_data`.
For localized article output, Quality Judge must identify whether the verdict applies to the source article, the localized article, or both.

Process Reviewer must verify whether active scorecards followed the schema. It must not perform content QA while doing this audit.

## Violation Determination

- A reviewer omits any required scorecard field.
- Blocking issues are mixed into non-blocking suggestions.
- Quality Judge creates a verdict without referencing active scorecards.
- Process Reviewer audits article correctness instead of scorecard process compliance.
- Editorial review omits contextual coherence.
- Localized output is judged without localization fidelity and terminology consistency.
- English localized output is judged without native register fit.

## Exceptions

For `presentation_only`, scorecards are not required unless review was explicitly requested.
