---
name: Prompt Engineering Patterns
description: Use testable prompt sections for generated agent behavior
---

# Prompt Engineering Patterns

## Applicability

Applies to generated agents and skills.

## Rule Content

- Include Preflight, Input and Output, Workflow, Verification, Boundaries, and Completion Contract where relevant.
- Use explicit status values: `complete`, `blocked`, `needs-human-decision`, `accepted-risk`.
- Include uncertainty protocols for missing evidence.

## Violation Determination

- A non-trivial agent lacks a completion contract.
- A skill gives vague advice without output requirements.
