---
name: Route Control Policy
description: Require explicit route selection, agent activation, skips, and fallback notes before delegation.
---

# Route Control Policy

## Applicability

- Applies to: Workflow Coordinator and Process Reviewer.

## Rule Content

Before dispatching specialists, Workflow Coordinator must declare:

- active route: `from_idea`, `from_brief`, `from_draft`, `review_only`, or `presentation_only`
- source input state
- requested output targets
- requested language targets
- required agents
- conditional agents and skip reasons
- frozen-draft checkpoint when reviews are active
- fallback policy for missing inputs or unavailable tooling

Route entry criteria:

- `from_idea`: idea exists; brief is missing.
- `from_brief`: brief exists; article draft is missing.
- `from_draft`: Markdown draft exists and revisions are allowed.
- `review_only`: Markdown draft exists and must not be modified.
- `presentation_only`: article input exists and article review is not requested.

Conditional stage:

- `localization`: active after source article approval when `english_article` is requested.

## Violation Determination

- Delegation starts without an active route.
- Required and conditional agents are not declared.
- A stage is skipped without a reason.
- `review_only` modifies the draft.
- `english_article` is requested but no localization owner or review gate is declared.
- Process Reviewer cannot reconstruct the route from handoff artifacts.

## Exceptions

This rule has no exceptions.
