---
name: Process Retrospective Audit
description: Audit route adherence, handoff quality, file ownership, and coordination efficiency after a run.
---

# Process Retrospective Audit

## Description

Use this skill after a route completes. It evaluates team process, not article correctness.

## Users

- Process Reviewer

## Core Knowledge

Review:

- route adherence
- handoff completeness
- required versus conditional agents
- frozen-draft discipline
- file ownership
- scorecard schema compliance
- contextual-coherence review gate
- fallback correctness
- localization ownership and review gates
- missed parallelism
- unresolved process risk

## Application Guide

1. Read coordinator route manifest and handoff artifacts.
2. Verify active route matched input and requested outputs.
3. Check whether required agents ran.
4. Check whether scorecards used the shared schema.
5. Check whether editorial review included contextual coherence when active.
6. Check whether fallback notes were honest and complete.
7. Check whether English article output, if requested, had writer ownership and review before packaging.
8. Return a retrospective with evidence and recommendations.

## Quality Checkpoints

- [ ] Retrospective does not perform content QA.
- [ ] Every process issue cites evidence.
- [ ] Recommendations are actionable.
- [ ] Missed handoffs or ownership conflicts are explicit.
- [ ] Contextual-coherence review gates are checked when editorial review was active.
- [ ] Localization ownership and review gates are checked when English output was requested.

## Example

### Input

`Coordinator skipped Editorial & Audience Reviewer on review_only without user narrowing.`

### Output

Process issue citing route-control and review-only rules, with recommendation to rerun the missing reviewer or document explicit user scope narrowing.
