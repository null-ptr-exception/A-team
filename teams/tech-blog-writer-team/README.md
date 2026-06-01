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

## Overview

Tech Blog Writer Team is a configurable multi-agent workflow for AWS-like technical blogs. It helps teams move from a raw idea, structured brief, or existing Markdown draft into a reviewed, revised, and publishable technical article. The same workflow can also produce English article variants, publication metadata, Gamma-ready prompts, slide-by-slide deck content, and `.pptx` artifacts when requested. Stages are optional where the selected route allows it, but review and packaging decisions stay consistent through one shared scorecard. Editorial review explicitly checks contextual coherence so paragraphs and sections do not appear abruptly or drift away from the article promise.

## Process At A Glance

The Workflow Coordinator first selects the route and requested outputs. If the run starts from an idea, Brief Strategist clarifies the reader, problem, promise, depth, angle, evidence needs, and output targets before writing begins. Technical Writer then drafts or revises the Markdown article. Technical Reviewer and Editorial & Audience Reviewer evaluate the frozen draft with the shared scorecard; editorial review includes paragraph-to-paragraph coherence, section transitions, and whether each section belongs in the article. Quality Judge turns those scorecards into a pass, revise, blocked, or insufficient-data verdict. After approval, Technical Writer can produce an English Markdown variant when `english_article` is requested. Publication Packager then builds the publication package, multilingual metadata, Gamma prompt/import text, deck content, and `.pptx` artifact or fallback note. Process Reviewer can audit the route, handoffs, review gates, and ownership after the run.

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
- English Markdown article with `english_article`
- publication package
- multilingual publication package
- Gamma prompt or import text
- slide-by-slide deck content
- `.pptx` deck artifact when tooling is available

If `.pptx` generation fails or is unavailable, Publication Packager returns deck content, Gamma prompt/import text, and an explicit fallback note.

When `english_article` is requested, the team creates an approved English Markdown variant before final packaging. The localization pass aims for native AWS-like technical English rather than literal translation, and editorial review checks for translation smell, register drift, awkward hedging, and source-language idiom transfer. Publication Packager then builds language-specific metadata and alternate/canonical relationships.

## How To Use

1. Pick a route based on your starting point.
2. Decide which outputs you want.
3. Provide the source article, brief, or idea.
4. Let the coordinator route work to the needed agents.
5. Use the shared scorecard to interpret review output.

### Input Checklist

Provide as much of the following as you already know:

- topic or source draft
- target reader
- desired level: `100`, `200`, `300`, or `400`
- prerequisites if the audience is expected to know something already
- requested output targets
- requested languages, if you want localized article output such as English
- whether the run should start from idea, brief, draft, review, or presentation only

If you do not know the level yet, the Brief Strategist can infer it and mark it as inferred.

## Common Workflows

### Start From An Idea

Use `from_idea` when you have a topic but not a real brief yet. The Brief Strategist should run a staged idea interview before drafting starts. It asks one decision question at a time, recommends an answer when useful, and keeps going until the article direction is clear enough to brief. If earlier context already answers a decision, it should not ask that question again.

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
- English article plus multilingual publication package
- Gamma prompt only
- deck content only
- `.pptx` only
- publication package plus all presentation outputs

Recommended combinations:

- article only: draft and review, no packaging
- article plus publication package: when you are ready to publish
- article plus publication package plus Gamma prompt: when you want a slide-friendly derivative
- article plus publication package plus deck content: when you need a slide outline or another deck system to consume it
- article plus publication package plus `.pptx`: when you want a ready-made deck artifact
- article plus English article plus multilingual package: when you want a source article and an English publishing variant
- presentation only: when the article is already approved or you only need derivatives

The team keeps Technical Writer as the owner of article text, including English localization. Publication Packager owns Gamma prompt/import text, deck content, `.pptx` output paths, and publication metadata for each approved language variant.

### Output Planner

| Goal | Route | Typical Outputs |
| --- | --- | --- |
| Draft a new article | `from_idea` | normalized brief, article draft, review loop, publication package |
| Draft from a known brief | `from_brief` | article draft, review loop, publication package |
| Repair or extend a draft | `from_draft` | revision pass, review loop, publication package |
| Get feedback only | `review_only` | scorecards and a Quality Judge verdict |
| Turn an article into slides | `presentation_only` | Gamma prompt/import text, deck content, `.pptx` when available |
| Publish and reuse the same content | `from_draft` or `presentation_only` | publication package plus one or more presentation outputs |
| Publish an English variant | `from_idea`, `from_brief`, or `from_draft` | approved source article, `article.en.md`, multilingual publication package |

## Agents

| Agent | What It Does | Use It When |
| --- | --- | --- |
| `workflow-coordinator` | Selects route, dispatches specialists, freezes review inputs, and synthesizes final status | always active |
| `brief-strategist` | Normalizes ideas, briefs, and draft context into a house brief | you need framing, scope, angle, or evidence needs |
| `technical-writer` | Drafts or revises the Markdown article | you need article text or a revision pass |
| `technical-writer` localization mode | Produces an English Markdown article from the approved source article | you request `english_article` |
| `technical-reviewer` | Reviews correctness, architecture, tradeoffs, and implementation guidance | you need technical validation |
| `editorial-audience-reviewer` | Reviews clarity, pedagogy, structure, contextual coherence, tone, and audience fit | you need writing quality and audience-fit feedback |
| `quality-judge` | Merges scorecards into a single verdict and next actions | review output is ready to synthesize |
| `publication-packager` | Builds publication metadata, multilingual packages, and presentation derivatives | you want metadata, Gamma text, deck content, or `.pptx` |
| `process-reviewer` | Audits route adherence, handoffs, and coordination quality | you want a process retrospective |

### Agent Selection Guide

- Use `workflow-coordinator` as the entry point for every run.
- Use `brief-strategist` when the topic is vague, the angle is unsettled, or you need a normalized brief. In `from_idea`, it should interview before briefing.
- Use `technical-writer` when you need a new draft or a revision pass.
- Use `technical-writer` localization mode when you need `article.en.md`.
- Use `technical-reviewer` when correctness, architecture, or tradeoffs are the main risk.
- Use `editorial-audience-reviewer` when clarity, pedagogy, contextual coherence, tone, or audience fit is the main risk.
- Use `quality-judge` when multiple scorecards need to become one verdict.
- Use `publication-packager` when you need publication metadata, Gamma prompt text, deck content, or `.pptx`.
- Use `process-reviewer` when you want a retrospective on how the run was coordinated.

### Idea Interview Shape

When `from_idea` starts, the Brief Strategist should work through the idea in this order:

1. target reader
2. reader problem
3. article promise
4. audience level
5. prerequisites
6. angle
7. evidence needs
8. output targets

That interview is there to stop the team from drafting before the direction is clear. It may finish in a few turns if the topic is already well specified, but it should not skip unresolved decisions just to reach the brief faster.

## Skills

| Skill | What It Covers | Used By |
| --- | --- | --- |
| `route-control-and-handoffs` | Route selection, handoff contracts, and skip/fallback rules | Workflow Coordinator, Process Reviewer |
| `aws-style-technical-blog-standard` | AWS-like technical blog tone, depth, and evidence expectations | Brief Strategist, Technical Writer, Reviewers, Publication Packager |
| `shared-review-scorecard` | Shared 1-5 review schema and verdict inputs | Reviewers, Quality Judge, Process Reviewer |
| `brief-strategy-and-outline` | Normalize idea or draft context into a brief and outline | Brief Strategist |
| `technical-drafting-and-revision` | Draft and revise Markdown articles without changing technical meaning | Technical Writer |
| `technical-localization-and-translation` | Produce English article variants while preserving technical meaning | Technical Writer |
| `technical-correctness-review` | Validate technical correctness and architecture reasoning | Technical Reviewer |
| `editorial-and-audience-fit-review` | Evaluate clarity, pedagogy, contextual coherence, tone, and audience fit | Editorial & Audience Reviewer |
| `verdict-aggregation-and-revision-routing` | Aggregate scorecards into one verdict and owner-tagged actions | Quality Judge |
| `publication-package-and-presentation-adaptation` | Build publication packages and presentation outputs | Publication Packager |
| `process-retrospective-audit` | Audit route adherence and coordination quality | Process Reviewer |

### Skill Selection Guide

- `route-control-and-handoffs`: use this to decide the route and keep handoffs explicit.
- `aws-style-technical-blog-standard`: use this whenever the article should feel like an AWS technical blog.
- `shared-review-scorecard`: use this for all review and judgment outputs.
- `brief-strategy-and-outline`: use this when you need to turn a topic into a brief. It includes the staged idea interview pattern for `from_idea`.
- `technical-drafting-and-revision`: use this when writing or revising the article.
- `technical-localization-and-translation`: use this when producing `english_article`.
- `technical-correctness-review`: use this when validating technical claims.
- `editorial-and-audience-fit-review`: use this when checking clarity, contextual coherence, and audience fit.
- `verdict-aggregation-and-revision-routing`: use this when you need one final verdict.
- `publication-package-and-presentation-adaptation`: use this when building publication or presentation derivatives.
- `process-retrospective-audit`: use this when auditing how the run went.

### Skill / Agent Matchups

- `from_idea`: `brief-strategy-and-outline` plus `route-control-and-handoffs`
- drafting: `technical-drafting-and-revision`
- English article output: `technical-localization-and-translation`
- correctness review: `technical-correctness-review`
- editorial review: `editorial-and-audience-fit-review`
- final verdict: `verdict-aggregation-and-revision-routing`
- publication or slides: `publication-package-and-presentation-adaptation`
- process audit: `process-retrospective-audit`

## Dual-Format Notes

Codex-native artifacts are canonical. Claude-compatible files exist only as export artifacts. If the team changes, regenerate the Codex-native package first and refresh the compatibility copies afterward.

## Important Rules

- `review_only` defaults to both technical and editorial reviewers unless the user narrows scope.
- Every article and derivative output must preserve audience level and prerequisites.
- Editorial review must score `contextual_coherence` and flag abrupt inserted paragraphs or disconnected sections.
- `english_article` is produced before packaging; Publication Packager must not translate article body text as part of metadata packaging.
- English article output gets editorial review by default; rerun technical review if localization changes technical meaning, code explanation, or architecture tradeoff wording.
- English localization should preserve source meaning while rewriting colloquial Chinese phrasing into native technical English register.
- Publication Packager owns Gamma prompt/import text, deck content, and `.pptx` artifacts or fallback notes.
- If `.pptx` generation or validation fails, the fallback must be explicit.

## Example Runs

### Example 1: New Blog Post

Input: a topic and a rough audience.

Route: `from_idea`

Process: Brief Strategist interviews until audience, reader problem, article promise, depth, angle, evidence needs, and output targets are clear.

Outputs: normalized brief, article draft, review scorecards, revision loop, publication package.

### Example 2: Existing Draft, Review Only

Input: a Markdown draft and a request for feedback only.

Route: `review_only`

Outputs: technical scorecard, editorial scorecard, Quality Judge verdict.

### Example 3: Article To Slides

Input: an approved article and a request for a deck.

Route: `presentation_only`

Outputs: Gamma prompt/import text, deck content, `.pptx` when available, fallback note if not.

### Example 4: Publish And Reuse

Input: a finished article plus a request for blog and deck outputs.

Route: `from_draft` or `presentation_only`, depending on whether the article still needs review.

Outputs: publication package, Gamma prompt, deck content, `.pptx` when available.

### Example 5: Publish With English Article

Input: an approved source article plus `english_article`.

Route: `from_draft` if review is still needed, or packaging flow after approval if the source article already passed.

Outputs: source Markdown, `article.en.md`, editorial scorecard for the English variant, multilingual publication package.

## Quick Reference

- Need a new article: use `from_idea` or `from_brief`
- Need to revise a draft: use `from_draft`
- Need feedback only: use `review_only`
- Need slides or `.pptx`: use `presentation_only`
- Need an English article: request `english_article`
- Need process feedback: inspect `process-reviewer`

## FAQ

- Do I need to pick a depth level? No, but the team works better when you do. If you do not, Brief Strategist can infer one and mark it as inferred.
- Can I use only the slide output? Yes. `presentation_only` can produce Gamma text, deck content, or `.pptx` without running article review.
- Can I skip technical review and keep editorial review only? Yes, but only if you explicitly narrow the scope; `review_only` defaults to both reviewers.
- Can the team start from a finished Markdown article? Yes. Use `from_draft` for revision and review, or `presentation_only` if the article is already approved.
- Does English output happen inside packaging? No. Technical Writer produces the English article first; Publication Packager packages approved language variants.
