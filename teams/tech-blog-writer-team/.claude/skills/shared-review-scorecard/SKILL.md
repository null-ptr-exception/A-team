---
name: Shared Review Scorecard
description: Produce and aggregate review findings with one consistent scorecard schema.
---

# Shared Review Scorecard

## Description

Use this skill whenever article quality, packaging quality, or process quality is evaluated.

## Users

- Technical Reviewer
- Editorial & Audience Reviewer
- Quality Judge
- Workflow Coordinator
- Process Reviewer

## Core Knowledge

Required schema:

- `score`: 1-5 for relevant dimensions
- `blocking_issues`
- `non_blocking_suggestions`
- `evidence`
- `revision_instructions`
- `confidence`
- `level_fit`

Score meanings:

- 1: unusable or unsafe
- 2: major gaps
- 3: acceptable with material revision
- 4: publishable with minor fixes
- 5: strong and ready

## Application Guide

1. Record only findings supported by evidence.
2. Classify blockers separately from suggestions.
3. Give revision instructions that identify an owner.
4. State confidence and why.
5. Judge fit against the declared audience level.
6. Return `insufficient_data` when evidence is missing.

## Quality Checkpoints

- [ ] Every issue has evidence.
- [ ] Blockers are actionable.
- [ ] Suggestions are not required for pass.
- [ ] Level fit is explicit.
- [ ] Verdicts are traceable to scorecards.

## Example

### Input

`The draft claims this cache design is always consistent but provides no invalidation details.`

### Output

Add a blocking issue with evidence, confidence, level-fit impact, and revision instructions to qualify consistency guarantees or add invalidation details.
