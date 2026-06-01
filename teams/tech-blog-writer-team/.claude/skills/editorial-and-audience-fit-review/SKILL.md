---
name: Editorial And Audience Fit Review
description: Review clarity, pedagogy, structure, tone, audience fit, and restrained PR alignment.
---

# Editorial And Audience Fit Review

## Description

Use this skill when evaluating whether the article is clear, useful, scan-friendly, and aligned with developer education or product engineering goals.
Use it for English article output to evaluate fluency, terminology consistency, and audience fit after localization.

## Users

- Editorial & Audience Reviewer

## Core Knowledge

Review these dimensions:

- structure and narrative flow
- contextual coherence across paragraphs and sections
- transition quality
- title and headings
- reader usefulness
- prerequisite clarity
- level fit from a pedagogy perspective
- tone and terminology
- product or PR overreach
- localization fluency and terminology consistency when reviewing English output

## Application Guide

1. Review the frozen draft against the brief.
2. Check whether the article teaches the intended reader effectively.
3. Trace each section back to the article promise and the previous section.
4. Flag paragraphs, examples, caveats, or product mentions that appear without setup or transition.
5. Flag vague, promotional, or unsupported phrasing.
6. Keep technical correctness claims out of scope unless they affect clarity.
7. Provide revision instructions that the writer can apply directly.
8. Emit the shared scorecard schema, including `contextual_coherence`.
9. For English output, verify that the article reads like native technical English while preserving the declared level and reader promise.

## Quality Checkpoints

- [ ] Feedback is about clarity, audience, structure, or tone.
- [ ] Contextual coherence is scored explicitly.
- [ ] No section or paragraph appears abruptly inserted.
- [ ] PR alignment does not override technical usefulness.
- [ ] Level fit is evaluated from reader experience.
- [ ] Blocking issues are publish-stopping editorial issues.
- [ ] English output is fluent and terminology is consistent when localization was requested.

## Example

### Input

`A draft opens with product claims before explaining the engineering problem.`

### Output

Editorial blocker or suggestion, depending on severity, asking the writer to lead with the practitioner problem and move product context later.
