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
- localization fluency, terminology consistency, and native-English technical register when reviewing English output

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
10. Flag any sentence that feels directly translated from Chinese rather than written in English for a technical audience.

## Quality Checkpoints

- [ ] Feedback is about clarity, audience, structure, or tone.
- [ ] Contextual coherence is scored explicitly.
- [ ] No section or paragraph appears abruptly inserted.
- [ ] PR alignment does not override technical usefulness.
- [ ] Level fit is evaluated from reader experience.
- [ ] Blocking issues are publish-stopping editorial issues.
- [ ] English output is fluent and terminology is consistent when localization was requested.
- [ ] English output avoids translation smell, including literal idiom mapping, overly casual quoted inner monologue, awkward hedging, or register-lowering word choices.

## English Localization Tone Review

Give high tone scores only when no sentence makes the reader notice the source language.

Strong English localization usually has:

- idiomatic technical headings instead of literal source-language structure
- consistent direct guidance when the article is prescriptive
- deliberate verb choices that match technical severity without sounding sensational
- conclusions that land the engineering lesson without sounding didactic

Deduct for:

- quoted inner monologue that feels natural in Chinese but too casual in English technical prose
- literal idiom transfer, such as commercial or colloquial phrases copied into English
- playful incident wording that works in Chinese but lowers the English technical register
- unnecessary hedge phrases that weaken explicit best-practice guidance

## Example

### Input

`A draft opens with product claims before explaining the engineering problem.`

### Output

Editorial blocker or suggestion, depending on severity, asking the writer to lead with the practitioner problem and move product context later.
