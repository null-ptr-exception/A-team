---
name: Verdict Aggregation And Revision Routing
description: Merge active reviewer scorecards into one verdict and owner-tagged revision plan.
---

# Verdict Aggregation And Revision Routing

## Description

Use this skill after active review scorecards are complete.

## Users

- Quality Judge

## Core Knowledge

Verdict values:

- `pass`: no blockers remain
- `revise`: blockers or required changes have an owner
- `blocked`: external input or unresolved conflict prevents judgment
- `insufficient_data`: required evidence is missing

## Application Guide

1. Verify all expected scorecards exist.
2. Confirm they refer to the same frozen draft.
3. Confirm whether the verdict is for the source article or a localized article variant.
4. Preserve audience level and prerequisites.
5. Treat unresolved contextual-coherence blockers as publish-blocking editorial issues.
6. Merge blockers and suggestions without losing source ownership.
7. Resolve conflicts by requesting targeted follow-up, not inventing evidence.
8. Emit one owner-tagged action list.

## Quality Checkpoints

- [ ] Verdict traces to scorecards.
- [ ] No blocker is dropped.
- [ ] Next actions have owners.
- [ ] Level metadata is preserved.
- [ ] Contextual-coherence blockers are carried forward.
- [ ] Source and localized article verdicts are not mixed.
- [ ] Packaging is allowed only after pass or explicit user override.

## Example

### Input

`Technical scorecard has two blockers; editorial scorecard has one suggestion.`

### Output

Verdict `revise`, owner Technical Writer, blockers copied with evidence, editorial suggestion listed as non-blocking.
