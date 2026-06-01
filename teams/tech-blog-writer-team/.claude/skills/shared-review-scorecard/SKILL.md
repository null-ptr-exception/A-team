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
- `contextual_coherence` when editorial review is active
- `localization_fidelity` when reviewing localized article output
- `terminology_consistency` when reviewing localized article output
- `native_register_fit` when reviewing localized English article output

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
7. For editorial review, judge whether paragraphs and sections connect to the surrounding context and article promise.
8. For English article output, judge whether the localized draft preserves source meaning, uses consistent technical terminology, and reads like native English technical prose rather than translation.

## Quality Checkpoints

- [ ] Every issue has evidence.
- [ ] Blockers are actionable.
- [ ] Suggestions are not required for pass.
- [ ] Level fit is explicit.
- [ ] Contextual coherence is explicit when editorial review is active.
- [ ] Localization fidelity and terminology consistency are explicit when localized output is reviewed.
- [ ] Native register fit is explicit when English localized output is reviewed.
- [ ] Verdicts are traceable to scorecards.

## Example

### Input

`The draft claims this cache design is always consistent but provides no invalidation details.`

### Output

Add a blocking issue with evidence, confidence, level-fit impact, and revision instructions to qualify consistency guarantees or add invalidation details.
