---
name: Frozen Draft Review Inputs
description: Require reviews and judgment to run against a stable draft snapshot.
---

# Frozen Draft Review Inputs

## Applicability

- Applies to: Workflow Coordinator, Technical Writer, reviewers, and Quality Judge.

## Rule Content

Before review begins, Workflow Coordinator must identify the frozen draft snapshot.

Technical Reviewer, Editorial & Audience Reviewer, and Quality Judge must reference that same snapshot. Any substantive article revision after review starts requires rerunning affected downstream review and judgment steps.

Localized article variants must have their own frozen snapshot. Source article scorecards and localized article scorecards must not be aggregated as if they reviewed the same artifact.

## Violation Determination

- Reviewers use different draft versions without a note.
- Quality Judge aggregates scorecards from incompatible draft versions.
- A substantive revision bypasses required rerun.
- Localized and source article reviews are mixed without distinct frozen snapshots.

## Exceptions

Typo-only changes may be recorded without rerun when they do not change technical meaning, structure, level, or claims.
