# Tech Blog Writer Team

This team designs, drafts, reviews, revises, packages, and repurposes AWS-like technical blog content for developer education and product engineering audiences.

Use the Codex-native package as the source of truth:

- `AGENTS.md`
- `.codex/config.toml`
- `agents/**/*.toml`
- `.codex/rules/`
- `.codex/skills/`
- `.agents/skills/`

`CLAUDE.md` and `.claude/` are compatibility exports for dual-format delivery. They are not the canonical runtime surface.

## What This Team Does

The team supports software technology, architecture design, and best-practice articles. It can start from:

- an idea
- a rough brief
- an existing Markdown draft

It can also generate derivative outputs after the article is approved.

## Supported Routes

- `from_idea`: turn an idea into a brief, draft, review loop, and package
- `from_brief`: start from a structured brief and draft the article
- `from_draft`: take an existing draft through revision and review
- `review_only`: review an existing draft without modifying it
- `presentation_only`: turn an article into presentation outputs without article review

## Output Targets

- final Markdown article
- publication package
- Gamma prompt or import text
- slide-by-slide deck content
- `.pptx` deck artifact when tooling is available

If `.pptx` generation fails or is unavailable, Publication Packager returns deck content, Gamma prompt/import text, and an explicit fallback note.

## How To Use

1. Pick a route based on your starting point.
2. Decide which outputs you want.
3. Provide the source article, brief, or idea.
4. Let the coordinator route work to the needed agents.
5. Use the shared scorecard to interpret review output.

## Common Workflows

### Start From An Idea

Use `from_idea` when you have a topic but not a real brief yet. The team will normalize the idea, draft the article, review it, and package it.

### Start From A Brief

Use `from_brief` when the angle, reader, and scope are already known. The team will move directly into drafting and review.

### Fix An Existing Draft

Use `from_draft` when you already have Markdown and want revisions or a full review cycle.

### Review Only

Use `review_only` when you want feedback on an existing draft but do not want the draft modified in the same run.

### Presentation Only

Use `presentation_only` when the article is already approved or you only need derivative outputs such as Gamma prompt text, deck content, or `.pptx`.

## Output Combinations

The output targets are independent. You can request any of these combinations:

- publication package only
- publication package plus Gamma prompt
- publication package plus deck content
- publication package plus `.pptx`
- Gamma prompt only
- deck content only
- `.pptx` only
- publication package plus all presentation outputs

The team keeps Publication Packager as the owner of Gamma prompt/import text, deck content, and `.pptx` output paths.

## Agents

| Agent | What It Does | Use It When |
| --- | --- | --- |
| `workflow-coordinator` | Selects route, dispatches specialists, freezes review inputs, and synthesizes final status | always active |
| `brief-strategist` | Normalizes ideas, briefs, and draft context into a house brief | you need framing, scope, angle, or evidence needs |
| `technical-writer` | Drafts or revises the Markdown article | you need article text or a revision pass |
| `technical-reviewer` | Reviews correctness, architecture, tradeoffs, and implementation guidance | you need technical validation |
| `editorial-audience-reviewer` | Reviews clarity, pedagogy, structure, tone, and audience fit | you need writing quality and audience-fit feedback |
| `quality-judge` | Merges scorecards into a single verdict and next actions | review output is ready to synthesize |
| `publication-packager` | Builds publication metadata and presentation derivatives | you want metadata, Gamma text, deck content, or `.pptx` |
| `process-reviewer` | Audits route adherence, handoffs, and coordination quality | you want a process retrospective |

## Skills

| Skill | What It Covers | Used By |
| --- | --- | --- |
| `route-control-and-handoffs` | Route selection, handoff contracts, and skip/fallback rules | Workflow Coordinator, Process Reviewer |
| `aws-style-technical-blog-standard` | AWS-like technical blog tone, depth, and evidence expectations | Brief Strategist, Technical Writer, Reviewers, Publication Packager |
| `shared-review-scorecard` | Shared 1-5 review schema and verdict inputs | Reviewers, Quality Judge, Process Reviewer |
| `brief-strategy-and-outline` | Normalize idea or draft context into a brief and outline | Brief Strategist |
| `technical-drafting-and-revision` | Draft and revise Markdown articles without changing technical meaning | Technical Writer |
| `technical-correctness-review` | Validate technical correctness and architecture reasoning | Technical Reviewer |
| `editorial-and-audience-fit-review` | Evaluate clarity, pedagogy, tone, and audience fit | Editorial & Audience Reviewer |
| `verdict-aggregation-and-revision-routing` | Aggregate scorecards into one verdict and owner-tagged actions | Quality Judge |
| `publication-package-and-presentation-adaptation` | Build publication packages and presentation outputs | Publication Packager |
| `process-retrospective-audit` | Audit route adherence and coordination quality | Process Reviewer |

## Dual-Format Notes

Codex-native artifacts are canonical. Claude-compatible files exist only as export artifacts. If the team changes, regenerate the Codex-native package first and refresh the compatibility copies afterward.

## Important Rules

- `review_only` defaults to both technical and editorial reviewers unless the user narrows scope.
- Every article and derivative output must preserve audience level and prerequisites.
- Publication Packager owns Gamma prompt/import text, deck content, and `.pptx` artifacts or fallback notes.
- If `.pptx` generation or validation fails, the fallback must be explicit.

## Quick Reference

- Need a new article: use `from_idea` or `from_brief`
- Need to revise a draft: use `from_draft`
- Need feedback only: use `review_only`
- Need slides or `.pptx`: use `presentation_only`
- Need process feedback: inspect `process-reviewer`
