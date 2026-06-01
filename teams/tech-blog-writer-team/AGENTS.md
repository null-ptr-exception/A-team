---
title: Tech Blog Writer Team Runtime
team: tech-blog-writer-team
format: codex-native
requested_delivery: dual-format
---

# Tech Blog Writer Team

## Objective

Design, draft, review, revise, package, and repurpose AWS-like technical blog articles for developer education and product engineering audiences.

Codex-native artifacts are canonical. Claude-compatible artifacts are compatibility exports and mapping references, not the source of truth.

## Scope

The team supports software technology, architecture design, and best-practice articles. It can start from an idea, a brief, or an existing Markdown draft.

Supported output targets:

- final Markdown article
- English Markdown article (`english_article`) as an optional localized output
- publication package with frontmatter, slug, title variants, excerpt, tags, SEO metadata, and OG/social copy
- multilingual publication package when multiple language variants are requested
- Gamma-ready prompt or import text
- slide-by-slide deck content
- `.pptx` deck artifact when tooling and validation are available

## Execution Model

Execution mode is `multi-agent`.

The coordinator is `workflow-coordinator`. It selects one active route, declares required and conditional agents, freezes review inputs, dispatches specialists, enforces quality gates, and returns the final status. It does not draft, review, judge, or package content.

Use this package from the team root. `.codex/config.toml` registers every agent through project-local `../agents/...` paths resolved relative to the `.codex/` directory.

## Routes

- `from_idea`: idea -> brief -> draft -> reviews -> judgment -> revision loop -> optional package
- `from_brief`: brief -> draft -> reviews -> judgment -> revision loop -> optional package
- `from_draft`: Markdown intake -> revision if requested -> reviews -> judgment -> optional package
- `review_only`: Markdown intake -> Technical Reviewer and Editorial & Audience Reviewer by default -> Quality Judge -> scorecard, with no draft modification
- `presentation_only`: article input -> Publication Packager -> Gamma prompt/import text, deck content, or `.pptx` output

The coordinator may skip conditional agents only when the route and requested outputs make the skip explicit.

## Localization Stage

When `english_article` is requested, the coordinator adds an optional localization stage after source article approval and before publication packaging. Technical Writer owns the English Markdown output in localization mode. Publication Packager packages the approved language variants; it must not translate or materially rewrite article body text during packaging.

The default English-output gate is Editorial & Audience Reviewer review of the English variant. Technical Reviewer must be rerun when localization changes technical claims, code explanations, command semantics, architecture tradeoffs, or evidence framing.

## Article Standard

Every article must declare or preserve:

- audience level: `100 Foundational`, `200 Intermediate`, `300 Advanced`, or `400 Expert`
- prerequisites when assumed knowledge is required
- target reader and practical use case
- core claims and evidence needs

The house style is AWS-like: problem-first, practical, architecture-aware, evidence-backed, and restrained in product or marketing tone.

## Shared Scorecard

Every active reviewer uses the same review schema:

- `score`: 1-5 by relevant dimension
- `blocking_issues`
- `non_blocking_suggestions`
- `evidence`
- `revision_instructions`
- `confidence`
- `level_fit`
- `contextual_coherence` when editorial review is active
- `localization_fidelity`, `terminology_consistency`, and `native_register_fit` when localized article output is evaluated

Quality Judge aggregates scorecards into one verdict: `pass`, `revise`, `blocked`, or `insufficient_data`.

## Roles

- Workflow Coordinator: route control, delegation, quality gates, fallback decisions
- Brief Strategist: normalized brief, outline, angle, audience level, evidence needs
- Technical Writer: Markdown draft, revision log, and English localization output when requested
- Technical Reviewer: correctness, architecture, tradeoffs, implementation guidance, level fit
- Editorial & Audience Reviewer: clarity, pedagogy, structure, contextual coherence, tone, audience fit, restrained PR alignment
- Quality Judge: scorecard aggregation, pass/revise verdict, owner-tagged next actions
- Publication Packager: publication bundle, multilingual metadata, Gamma prompt/import text, deck content, `.pptx` artifact or fallback note
- Process Reviewer: route adherence, handoff quality, coordination efficiency, missed opportunities

## Fallbacks

If `.pptx` generation or validation is unavailable, Publication Packager must return deck content, Gamma prompt/import text, and an explicit fallback note. It must not claim a deck artifact exists.

If a technical claim cannot be verified, reviewers must mark the claim as unsupported and provide evidence requests rather than fabricating certainty.

## Dual-Format Boundary

Codex-native files are canonical:

- `AGENTS.md`
- `.codex/config.toml`
- `agents/**/*.toml`
- `.codex/rules/*.md`
- `.codex/skills/*/SKILL.md`
- `.agents/skills/*/SKILL.md`
- `.codex/docs/format-mapping.md`
- `.codex/docs/format-mapping.manifest.yaml`

Claude-compatible files are generated only as export artifacts. Do not edit them as the source of truth.
