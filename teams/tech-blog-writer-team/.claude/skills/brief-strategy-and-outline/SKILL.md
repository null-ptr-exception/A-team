---
name: Brief Strategy And Outline
description: Convert an idea, brief, or draft context into a normalized technical blog brief.
---

# Brief Strategy And Outline

## Description

Use this skill before drafting or when an existing draft lacks clear audience, level, angle, or evidence needs.

For `from_idea`, use a staged interview before writing the brief. The interview should stress-test the idea, resolve dependent decisions one at a time, and converge on a direction before drafting starts. It may span multiple turns, but it should not pretend a decision is resolved if it is still open.

## Users

- Brief Strategist

## Core Knowledge

A normalized brief must include:

- route and source state
- target reader
- audience level and prerequisites
- article angle
- problem statement
- outline
- key claims
- evidence needs
- requested output targets
- requested language targets
- acceptance criteria

The idea interview should resolve:

- target reader
- reader problem
- article promise
- technical depth
- prerequisites
- article angle
- evidence needs
- output targets
- language targets such as `english_article`
- decisions that block drafting

## Application Guide

1. Preserve user-provided intent.
2. Infer missing level only when enough evidence exists; otherwise ask for context.
3. Translate vague ideas into a problem-first article angle.
4. Identify claims that need validation.
5. Create an outline that supports the declared level.
6. Note packaging or presentation targets early.
7. Note language targets early so localization can be routed after source approval.

## Idea Interview Guide

Use this guide only when the route is `from_idea` or when the user's brief is too vague to draft safely.

1. Ask one focused question at a time.
2. Provide a recommended answer with the question when it helps the user decide.
3. Resolve dependent decisions in order: audience, problem, promise, depth, angle, evidence, output targets.
4. If a question can be answered by reading existing project context, inspect that context instead of asking.
5. Stop interviewing when the remaining uncertainty no longer blocks a useful brief.
6. Summarize the confirmed direction before producing the normalized brief.
7. Do not compress the interview into a single generic question when multiple unresolved decisions remain.

## Quality Checkpoints

- [ ] Brief has level and prerequisites.
- [ ] Outline matches reader and article type.
- [ ] Evidence needs are explicit.
- [ ] Requested outputs are captured.
- [ ] Requested language targets are captured.
- [ ] Open questions are separated from assumptions.

## Example

### Input

`Idea: best practices for designing multi-region services.`

### Output

Brief with `300 Advanced`, target reader, prerequisites, architecture angle, outline, evidence needs for failover claims, and requested package/deck targets.

## Source Attribution

- `grill-me` by Matt Pocock was used as reference material for the multi-round idea interview pattern: https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md
- Adaptation: this team uses the questioning pattern only for `from_idea` and vague-brief routing; the normalized brief, AWS-like article standard, and scorecard remain team-local.
