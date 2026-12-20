---
name: AWS Style Technical Blog Standard
description: Apply the house standard for AWS-like developer education and product engineering articles.
---

# AWS Style Technical Blog Standard

## Description

Use this skill when briefing, drafting, reviewing, or packaging technical blog content. It keeps the article practical, architecture-aware, evidence-backed, and restrained in product tone.

## Users

- Brief Strategist
- Technical Writer
- Technical Reviewer
- Editorial & Audience Reviewer
- Publication Packager

## Core Knowledge

Every article should identify:

- target reader
- audience level: `100`, `200`, `300`, or `400`
- prerequisites
- problem or scenario
- practical outcome
- architecture decisions and tradeoffs when relevant
- evidence needed for claims
- language variant when localized output is requested

## Application Guide

1. Start from the reader problem, not the product.
2. State the article level and prerequisites.
3. Explain concepts through architecture decisions, operational concerns, examples, or implementation steps.
4. Separate proven claims from assumptions.
5. Use direct technical prose and avoid promotional overreach.
6. Preserve level metadata in metadata, scorecards, verdicts, and decks.
7. For English article variants, prefer fluent AWS-like English while preserving approved technical meaning.

## Quality Checkpoints

- [ ] Reader value is explicit in the opening.
- [ ] Level and prerequisites are declared.
- [ ] Technical claims have evidence or evidence requests.
- [ ] Tradeoffs are named when architecture guidance is given.
- [ ] Product or PR language does not overwhelm technical usefulness.
- [ ] Localized variants preserve the same reader promise and technical stance.

## Example

### Input

`Write about choosing event-driven architecture for order processing.`

### Output

Declare `300 Advanced`, name prerequisites, frame the operational problem, compare tradeoffs, include failure modes, and keep product claims secondary to engineering guidance.

## Source Attribution

- AWS Architecture Blog style and difficulty-level references from Phase 1 discovery.
- Google Developer Documentation Style Guide used as reference material.
- Sentry `blog-writing-guide` used as reference/adaptation input only; no runtime skill was copied.
