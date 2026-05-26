---
name: Feedback And Checkpointing
description: Limit automated repair loops and preserve resumable case state
---

# Feedback And Checkpointing

## Applicability

Applies to every feedback loop.

## Rule Content

- Each loop has at most three automatic repair attempts.
- Mark semantic ambiguity, business decisions, unreliable baselines, rollback data repair, and approval failures as `needs-human-decision`.
- Preserve each attempt with cause, change, evidence, result, and downstream impact.
- Resume from the latest valid affected checkpoint and rerun only impacted downstream artifacts.

## Violation Determination

- An agent performs a fourth automatic repair attempt without human decision.
- A human hint causes a full restart when an affected checkpoint exists.
- Attempt history is overwritten or omitted.
