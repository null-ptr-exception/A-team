---
name: Technical Correctness Review
description: Review article correctness, architecture reasoning, tradeoffs, implementation guidance, and level fit.
---

# Technical Correctness Review

## Description

Use this skill when evaluating whether the article's technical content is accurate, useful, and appropriate for its declared audience level.

## Users

- Technical Reviewer

## Core Knowledge

Review these dimensions:

- factual correctness
- architecture soundness
- tradeoff quality
- implementation guidance
- reproducibility or evidence
- unsupported claims
- level fit

## Application Guide

1. Review the frozen draft and brief together.
2. Identify each technical claim that is wrong, unsupported, or incomplete.
3. Distinguish blockers from improvements.
4. Provide precise correction instructions.
5. Do not rewrite editorial flow unless the issue affects technical meaning.
6. Emit the shared scorecard schema.

## Quality Checkpoints

- [ ] Findings cite draft evidence.
- [ ] Architecture advice includes tradeoffs.
- [ ] Unsupported claims are marked.
- [ ] Blocking issues are limited to publish-stopping problems.
- [ ] Scorecard includes confidence and level fit.

## Example

### Input

`A 300-level draft recommends active-active writes without conflict resolution.`

### Output

Blocking technical issue with evidence, required conflict-resolution discussion, level-fit note, and revision instructions.
