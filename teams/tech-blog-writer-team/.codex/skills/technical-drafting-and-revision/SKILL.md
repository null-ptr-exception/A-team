---
name: Technical Drafting And Revision
description: Draft or revise Markdown technical blog articles while preserving technical meaning and review intent.
---

# Technical Drafting And Revision

## Description

Use this skill when writing a new article, applying Quality Judge revision instructions to an existing draft, or preparing article Markdown for a later localization stage.

## Users

- Technical Writer

## Core Knowledge

The article must preserve:

- brief intent
- audience level
- prerequisites
- technical claims and evidence status
- revision instructions
- Markdown structure
- contextual coherence across inserted or revised paragraphs
- localization handoff needs when `english_article` is requested

## Application Guide

1. Start from the normalized brief or approved revision instructions.
2. Draft in Markdown with clear headings and code/config blocks where useful.
3. Label assumptions and unsupported claims.
4. Explain architecture tradeoffs when making recommendations.
5. Apply only owner-tagged revisions assigned to Technical Writer.
6. Maintain a revision log for changed sections and claim changes.
7. Add transitions when revisions introduce new examples, caveats, product mentions, or side notes.
8. When `english_article` is requested, preserve terminology notes, source-language phrases that require careful translation, and any claims that must stay word-for-word equivalent.

## Quality Checkpoints

- [ ] Draft matches route and brief.
- [ ] Level and prerequisites are present.
- [ ] Technical meaning is not changed silently.
- [ ] New or revised sections connect to surrounding context.
- [ ] Revision log explains substantive changes.
- [ ] Draft is ready to freeze for review.
- [ ] Localization handoff notes exist when English output is requested.

## Example

### Input

`Revise blocker: clarify retry backoff and idempotency requirements.`

### Output

Update the relevant section, preserve the article level, add idempotency guidance, and record the changed sections in the revision log.
