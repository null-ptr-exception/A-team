---
name: Technical Localization And Translation
description: Use when producing an English Markdown article from an approved technical blog source article.
---

# Technical Localization And Translation

## Description

Use this skill after the source article has passed or when the user explicitly requests `english_article` from an approved draft. The goal is an English technical article, not a literal sentence-by-sentence translation.

## Users

- Technical Writer

## Core Knowledge

The English article must preserve:

- approved technical meaning
- audience level and prerequisites
- architecture tradeoffs
- code, command, and API semantics
- evidence status and uncertainty
- article promise and reader outcome

Localization may adapt:

- title and headings
- sentence structure and paragraph flow
- idioms and examples that do not affect technical meaning
- SEO phrasing when the publication package needs it

## Application Guide

1. Start from the approved source article and its verdict.
2. Produce `article.en.md` or the requested English Markdown path.
3. Prefer fluent AWS-like English technical writing over literal translation.
4. Keep code blocks, CLI commands, API names, version numbers, metrics, and citations unchanged unless the source verdict explicitly requires a change.
5. Add a localization note when a term has no exact English equivalent or when a translation choice affects nuance.
6. Mark any technical sentence that had to be materially rephrased and may need Technical Reviewer attention.
7. Return a localization change log with terminology decisions and review triggers.

## Review Triggers

Rerun Technical Reviewer when localization changes:

- technical claims
- code explanations
- command behavior
- architecture tradeoffs
- consistency, availability, performance, security, or cost framing
- evidence interpretation

Editorial & Audience Reviewer should review every English article output unless the user explicitly skips it.

## Quality Checkpoints

- [ ] English article preserves approved technical meaning.
- [ ] Level and prerequisites are present.
- [ ] Terminology is consistent.
- [ ] Code, commands, APIs, metrics, and citations are preserved.
- [ ] Review triggers are clearly marked.
- [ ] Localization change log is present.

## Example

### Input

`Approved zh-TW Markdown article; output requested: english_article.`

### Output

`article.en.md` with fluent English technical prose, unchanged code blocks, preserved level and prerequisites, terminology notes, and review triggers for any materially rephrased technical statements.
