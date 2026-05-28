---
name: Review Only Default Reviewers
description: Require both content reviewers for review-only unless the user narrows scope.
---

# Review Only Default Reviewers

## Applicability

- Applies to: Workflow Coordinator, Technical Reviewer, Editorial & Audience Reviewer, and Quality Judge.

## Rule Content

For `review_only`, Workflow Coordinator must dispatch both Technical Reviewer and Editorial & Audience Reviewer by default.

The coordinator may dispatch only one reviewer only when the user explicitly narrows the review scope.

## Violation Determination

- `review_only` runs only one reviewer without an explicit narrowed-scope request.
- Quality Judge treats a narrowed single-review result as a complete dual-review verdict.
- The route summary does not say which reviewers were active.

## Exceptions

If a reviewer is blocked by missing context, Quality Judge may return `insufficient_data` instead of waiting indefinitely.
