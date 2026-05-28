---
name: Technical Drafting And Revision
description: Draft or revise Markdown technical blog articles while preserving technical meaning and review intent.
---

# Technical Drafting And Revision

## Description

Use this skill when writing a new article or applying Quality Judge revision instructions to an existing draft.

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

## Application Guide

1. Start from the normalized brief or approved revision instructions.
2. Draft in Markdown with clear headings and code/config blocks where useful.
3. Label assumptions and unsupported claims.
4. Explain architecture tradeoffs when making recommendations.
5. Apply only owner-tagged revisions assigned to Technical Writer.
6. Maintain a revision log for changed sections and claim changes.

## Quality Checkpoints

- [ ] Draft matches route and brief.
- [ ] Level and prerequisites are present.
- [ ] Technical meaning is not changed silently.
- [ ] Revision log explains substantive changes.
- [ ] Draft is ready to freeze for review.

## Example

### Input

`Revise blocker: clarify retry backoff and idempotency requirements.`

### Output

Update the relevant section, preserve the article level, add idempotency guidance, and record the changed sections in the revision log.
