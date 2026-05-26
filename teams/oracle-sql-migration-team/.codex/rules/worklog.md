---
name: Worklog
description: Maintain traceable case evidence and decision history
---

# Worklog

## Applicability

Applies to every agent working on a migration case.

## Rule Content

- Keep case evidence under `cases/{case-id}/`.
- Record inputs, assumptions, attempts, validation output, human decisions, and blockers.
- Link every go/no-go decision to evidence.
- Store bulky outputs as artifacts and return summaries in agent responses.

## Violation Determination

- A gate is marked complete without evidence.
- A human decision is used without a `human-decision-log` entry.
- A failed attempt is overwritten instead of recorded.
