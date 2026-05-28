---
name: Route Control And Handoffs
description: Select the active article workflow route and maintain explicit handoff contracts.
---

# Route Control And Handoffs

## Description

Use this skill when starting or resuming any team run. It turns the user's input state and requested outputs into one route, required agents, conditional agents, and handoff artifacts.

## Users

- Workflow Coordinator
- Process Reviewer

## Core Knowledge

Supported routes:

- `from_idea`: idea exists, brief and draft are missing
- `from_brief`: brief exists, draft is missing
- `from_draft`: Markdown draft exists and revision is allowed
- `review_only`: Markdown draft exists and must not be modified
- `presentation_only`: article input exists and only derivative outputs are requested

## Application Guide

1. Identify source input state.
2. Identify requested outputs.
3. Select exactly one active route.
4. Declare required and conditional agents.
5. Record skipped stages with reasons.
6. Freeze draft snapshot before review.
7. Attach handoff artifact names and owners.
8. Declare fallback policy for missing inputs or unavailable tools.

## Quality Checkpoints

- [ ] Active route is explicit.
- [ ] Required and conditional agents are listed.
- [ ] Skip reasons are documented.
- [ ] Handoff owner and output artifact are named.
- [ ] `review_only` preserves source draft unchanged.

## Example

### Input

`Review this existing Markdown article and prepare publication metadata.`

### Output

Route: `from_draft`; active agents: Technical Reviewer, Editorial & Audience Reviewer, Quality Judge, Publication Packager; frozen draft: source Markdown path; package target: publication bundle.
