---
title: Skills and Rules Plan - tech-blog-writer-team
phase: planning
status: complete
---

# Skills and Rules Plan: tech-blog-writer-team

## External Skills Discovery

### Search Summary

- Sources searched: local `.agents/skills/`, local `.codex/skills/`, installed `/root/.codex/skills/`, public GitHub skill repositories, official Gamma docs, official PptxGenJS docs, and Google developer writing guidance.
- Enabled-source note: `.agents/skills/skill-discovery/config.example.json` enables `skillsmp`, `aitmpl`, and `github`, but this runtime exposes only local skill directories plus public web/GitHub access, so those were the accessible sources used for the mandatory search step.
- Capability search variants:
  - Route control and handoffs: `agent skill workflow route control`, `multi-agent handoff checklist skill`, `review route coordinator skill`.
  - Technical blog writing and review: `technical blog writing skill developer audience`, `engineering blog writing guide skill`, `technical article review skill markdown`.
  - Review scorecards and evidence: `structured manuscript review skill evidence rubric`, `editorial review skill technical writing`, `technical peer review skill actionable feedback`.
  - Presentation packaging: `pptx agent skill`, `Gamma import presentation docs`, `PptxGenJS presentation skill`.
- Total candidates found: 11 promising candidates reviewed.
- Recommended for direct runtime reuse: 1 (`slides`).
- Recommended for reference/adaptation input: 1 (`blog-writing-guide`).
- Other reference materials: 6.
- Discarded: 3, because they were too brand-specific, too academic, too generic, or redundant with a better local/installed option.

### Recommended External Skills

#### slides (Score: 4.6)

- Source: `/root/.codex/skills/slides/SKILL.md`
- Relevance: very high for the confirmed `.pptx` output path owned by Publication Packager.
- Quality: high; the skill already defines editable `.pptx` generation, validation, overflow checks, and rebuildable JS source.
- Freshness: current installed system skill in this runtime.
- Adoption: high within the available Codex skill surface for deck work.
- Integration: direct reuse inside `publication-package-and-presentation-adaptation` whenever the requested target includes an actual `.pptx` artifact.
- Target agents: Publication Packager.

#### blog-writing-guide (Score: 3.6, Reference/Adaptation Only)

- Source: https://github.com/getsentry/skills/blob/main/plugins/sentry-skills/skills/blog-writing-guide/SKILL.md
- Relevance: high for engineering-blog structure, review heuristics, and developer-audience writing discipline.
- Quality: medium-high; it encodes an explicit quality bar and blog-post review workflow.
- Freshness: current public GitHub skill.
- Adoption: moderate; public skill from a real engineering blog workflow, but not a broad cross-project standard.
- Integration: reference/adaptation input only; do not mirror or install as a runtime skill unless the plan is explicitly changed. Adapt structure and evaluation ideas only; replace Sentry-specific voice and brand assumptions with the AWS-like positioning confirmed in Phase 1.
- Target agents: Brief Strategist, Technical Writer, Editorial & Audience Reviewer.

### Reference Materials

#### SciWrite (Score: 3.3)

- Source: https://github.com/labarba/sciwrite
- Useful content: structured writing-review workflow, clear issue framing, and revision-oriented feedback language.
- Target capability: Editorial & Audience Reviewer and shared scorecard phrasing.

#### Econ Writing Skill (Score: 3.0)

- Source: https://github.com/hanlulong/econ-writing-skill
- Useful content: section-by-section writing scaffolds, title evaluation ideas, and reader-first prose rules.
- Target capability: article structure and title/excerpt heuristics.

#### Google Developer Documentation Style Guide (Score: 3.4)

- Source: https://developers.google.com/style/
- Useful content: developer-audience clarity, terminology consistency, and project-specific-style-first guidance.
- Target capability: AWS-like technical writing baseline for writer and editorial review.

#### Gamma Developer Docs (Score: 3.2)

- Source: https://developers.gamma.app/
- Useful content: current API/export model, `inputText` generation flow, and exported artifact URLs.
- Target capability: future automation boundary and tooling-split trigger for Publication Packager.

#### Gamma Import / Export Help (Score: 3.4)

- Source: https://help.gamma.app/en/articles/11047840-how-can-i-import-slides-or-documents-into-gamma and https://help.gamma.app/en/articles/8022861-what-s-the-easiest-way-to-export-my-gamma
- Useful content: current plain-import vs AI-import behavior, import text limitations, and current PPTX export path.
- Target capability: Gamma prompt/import text contract and explicit fallback notes.

#### PptxGenJS (Score: 3.5)

- Source: https://github.com/gitbrent/PptxGenJS
- Useful content: OOXML-based editable PowerPoint generation in JavaScript and compatibility expectations.
- Target capability: technical backing for the installed `slides` skill and `.pptx` generation path.

### Discarded Candidates

- `slides-cog`: discarded because it overlaps with the stronger installed `slides` skill and adds extra agent-mode assumptions the team does not need.
- Generic `blog-post` / `docs-writing` skills from public registries: discarded because they skew toward generic listicles or broad docs hygiene rather than AWS-like technical depth and shared scorecard review.
- `humanize-writing` / `humanizer` style skills: discarded because anti-detection rewriting conflicts with evidence-first technical writing and could distort approved meaning.

## Skills

### route-control-and-handoffs (Shared)

- Description: Select the active route, enforce route-entry criteria, declare required and conditional agents, and keep handoff artifacts and file ownership explicit.
- Origin: custom from Phase 1 route matrix, audit constraints, and `review_only` default-reviewer decision.
- Users: Workflow Coordinator, Process Reviewer.
- Core content:
  - route-entry criteria for `from_idea`, `from_brief`, `from_draft`, `review_only`, and `presentation_only`
  - required versus conditional agent matrix per route
  - `review_only` default to both review roles unless narrowed
  - skip authority, fallback authority, and escalation conditions
  - handoff artifact names and ownership boundaries
  - frozen-draft checkpoints and rerun conditions

### aws-style-technical-blog-standard (Shared)

- Description: Encode the house standard for developer education and product engineering posts with AWS-like depth, tone, and evidence expectations.
- Origin: custom, informed by confirmed AWS references, Google developer writing guidance, and the external `blog-writing-guide` structure.
- Users: Brief Strategist, Technical Writer, Technical Reviewer, Editorial & Audience Reviewer, Publication Packager.
- Core content:
  - problem-first framing and explicit reader value
  - 100/200/300/400 audience-level model plus prerequisites
  - architecture, tradeoff, and implementation guidance expectations
  - evidence-backed claims and unsupported-claim handling
  - restrained product/marketing tone
  - title, excerpt, tag, and metadata heuristics that stay faithful to the article

### shared-review-scorecard (Shared)

- Description: Normalize all review and judgment outputs to one schema and one quality gate.
- Origin: custom from Phase 1 shared-scorecard decision, informed by SciWrite-style structured review patterns.
- Users: Technical Reviewer, Editorial & Audience Reviewer, Quality Judge, Workflow Coordinator, Process Reviewer.
- Core content:
  - 1-5 score definitions
  - `blocking_issues` versus `non_blocking_suggestions`
  - evidence and confidence requirements
  - revision instruction format
  - level-fit checks
  - pass/revise aggregation thresholds and verdict schema

### brief-strategy-and-outline (Specialized)

- Description: Turn an idea, brief, or existing draft context into a normalized brief with angle, outline, evidence needs, and success criteria.
- Origin: custom from Phase 1 role design.
- Users: Brief Strategist.
- Core content:
  - input normalization for idea, brief, and draft-start routes
  - audience and level declaration
  - problem statement, key claims, outline, and prerequisite plan
  - evidence-needs register
  - requested output-target capture for packaging and presentation

### technical-drafting-and-revision (Specialized)

- Description: Draft or revise the Markdown article while preserving brief intent, technical meaning, and level fit.
- Origin: custom from Phase 1 role design and shared house standard.
- Users: Technical Writer.
- Core content:
  - article skeleton from the approved brief
  - revision-loop integration from Quality Judge verdicts
  - claim phrasing that distinguishes explanation from assertion
  - examples, architecture reasoning, and tradeoff narration
  - change-log discipline when revising existing drafts

### technical-correctness-review (Specialized)

- Description: Review technical correctness, architecture soundness, tradeoffs, and implementation guidance.
- Origin: custom from Phase 1 role design.
- Users: Technical Reviewer.
- Core content:
  - factual and architectural claim audit
  - level-fit validation against the declared audience
  - unsupported-claim detection
  - precise correction guidance
  - blocker versus suggestion discipline

### editorial-and-audience-fit-review (Specialized)

- Description: Review clarity, pedagogy, structure, tone, and developer-audience fit without drifting into technical QA.
- Origin: custom from Phase 1 role design, informed by Google developer writing guidance and external blog-writing references.
- Users: Editorial & Audience Reviewer.
- Core content:
  - flow, heading, and section clarity checks
  - title, excerpt, and summary readability
  - level-appropriateness and prerequisite clarity
  - PR/marketing overreach detection
  - actionability and scanability checks

### verdict-aggregation-and-revision-routing (Specialized)

- Description: Merge active reviewer scorecards into one pass/revise verdict with owner-tagged actions.
- Origin: custom from Phase 1 role design.
- Users: Quality Judge.
- Core content:
  - scorecard merge logic
  - blocker resolution and conflict handling
  - single verdict output format
  - revision-owner tagging
  - packaging-release gate after review

### publication-package-and-presentation-adaptation (Specialized)

- Description: Build the publication package and derivative presentation outputs while keeping them faithful to the approved article.
- Origin: custom, with direct reuse of `slides` and reference support from current Gamma docs.
- Users: Publication Packager.
- Core content:
  - minimum publication bundle: final Markdown, frontmatter, slug, title variants, excerpt, tags, SEO metadata, OG/social copy
  - target matrix for publication package, Gamma prompt/import text, deck content, and `.pptx`
  - direct `slides` skill path for editable `.pptx` generation
  - Gamma-ready prompt/import text for copy-paste or future API automation
  - explicit fallback order: if `.pptx` tooling is unavailable or validation fails, deliver deck content plus Gamma prompt/import text plus a fallback note instead of fabricating the artifact
  - consistency checks between article, metadata, and presentation outputs

### process-retrospective-audit (Specialized)

- Description: Audit route adherence, handoff quality, coordination efficiency, and fallback correctness after the run.
- Origin: custom from Phase 1 role design and reviewer mandate.
- Users: Process Reviewer.
- Core content:
  - route-adherence review
  - handoff completeness and file-ownership audit
  - missed parallelism and coordinator bottleneck checks
  - scorecard-schema compliance audit
  - fallback appropriateness review
  - retrospective report with evidence and recommendations

## Rules

### Team-Level Rules

1. `route-control-policy`: Workflow Coordinator must declare one active route, required agents, conditional agents, and any skips or fallbacks before delegating work.
2. `shared-scorecard-contract`: Every active reviewer must emit the shared schema with `score`, `blocking_issues`, `non_blocking_suggestions`, `evidence`, `revision_instructions`, `confidence`, and `level_fit`.
3. `audience-level-and-prerequisites`: Every brief, draft, review, verdict, and package must declare or preserve the article’s 100/200/300/400 level and prerequisites.
4. `review-only-default-reviewers`: `review_only` runs both Technical Reviewer and Editorial & Audience Reviewer unless the user explicitly narrows scope.
5. `publication-package-minimum`: The publication bundle is incomplete unless it includes final Markdown, frontmatter, slug, title variants, excerpt, tags, SEO metadata, and OG/social copy.
6. `presentation-output-ownership`: Publication Packager owns Gamma prompt/import text, deck content, and `.pptx` outputs unless a later tooling decision explicitly splits that surface.
7. `pptx-fallback-policy`: If `.pptx` generation or validation is unavailable, the team must return deck content, Gamma prompt/import text, and an explicit fallback note instead of pretending the deck exists.
8. `frozen-draft-review-inputs`: Reviewers and Quality Judge operate on a frozen draft snapshot; any substantive revision restarts the relevant downstream review and judgment steps.
9. `codex-canonical-dual-format`: Generated team artifacts remain Codex-native canonical, with dual-format support retained only through mapping artifacts.
10. `multi-agent-registry-and-file-ownership`: The runtime must use `.codex/config.toml` plus `agents/*.toml`, and parallel work must keep file ownership non-overlapping.

### Role-Level Rules

1. `coordinator-non-authoring`: Workflow Coordinator routes, gates, and escalates but does not draft article text, perform specialist review, or package outputs.
2. `brief-strategist-owns-brief`: Only Brief Strategist owns the normalized brief artifact; changes flow through coordinator-managed revisions rather than ad hoc edits by downstream roles.
3. `reviewer-scope-separation`: Technical Reviewer stays on correctness and tradeoffs; Editorial & Audience Reviewer stays on clarity, pedagogy, tone, and audience fit.
4. `quality-judge-aggregation-only`: Quality Judge synthesizes reviewer outputs and next actions; it does not invent new review evidence or rewrite the article.
5. `publication-packager-target-fidelity`: Publication Packager may adapt the format, but it may not change approved technical meaning without reopening review.
6. `process-reviewer-not-content-qa`: Process Reviewer audits coordination quality and route adherence only, not article correctness.

## AGENTS.md vs Rules Allocation

### Content for AGENTS.md

- Team purpose, supported entry routes, and the user-facing route menu.
- High-level role map and coordinator contract for the multi-agent workflow.
- Canonical Codex-native package layout and dual-format compatibility note.
- House editorial positioning: developer education, product engineering, AWS-like technical depth, explicit audience level, and evidence-backed claims.
- High-level scorecard shape and `review_only` default behavior.
- Output target menu: publication package, Gamma prompt/import text, deck content, `.pptx`.
- Summary of deck fallback behavior and when a fallback note appears.
- Universal collaboration norms: frozen review inputs, explicit ownership, and no overlapping artifact writes.

### Content for .codex/rules/

- `route-control-policy`
- `shared-scorecard-contract`
- `audience-level-and-prerequisites`
- `review-only-default-reviewers`
- `publication-package-minimum`
- `presentation-output-ownership`
- `pptx-fallback-policy`
- `frozen-draft-review-inputs`
- `coordinator-non-authoring`
- `brief-strategist-owns-brief`
- `reviewer-scope-separation`
- `quality-judge-aggregation-only`
- `publication-packager-target-fidelity`
- `process-reviewer-not-content-qa`
- `codex-canonical-dual-format`
- `multi-agent-registry-and-file-ownership`
- inherited baseline runtime rules: `.codex/rules/codex-native-output.md`, `.codex/rules/codex-runtime-config.md`, `.codex/rules/context-isolation.md`, and `.codex/rules/reviewer-mandate.md`

## Format Delivery Plan

- Requested delivery format: `dual-format`.
- Canonical authored format: `codex-native`.
- Multi-agent registry: `teams/tech-blog-writer-team/.codex/config.toml` registers `../agents/coordinator.toml` plus specialist `../agents/**/*.toml` files relative to the `.codex/` directory.
- Canonical authored surfaces: `AGENTS.md`, `.codex/rules/`, `.codex/skills/`, `.agents/skills/`, and `agents/`.
- Retained mapping artifacts: `teams/tech-blog-writer-team/.codex/docs/format-mapping.md`, `teams/tech-blog-writer-team/.codex/docs/format-mapping.manifest.yaml`, plus sidecars for TOML-only runtime metadata when Claude export would otherwise be lossy.
- Claude compatibility stance: preserve mapping for later export; do not make `.claude/` a runtime dependency during normal generation.
- Lossy conversion risks: route-control logic, `review_only` reviewer defaults, Codex agent TOML runtime metadata, and the `slides`-backed `.pptx` fallback policy do not map one-to-one into Claude and must be called out explicitly in the mapping artifacts.

## Agent-Skill-Rule Mapping Table

| Agent | Skills | Origin | Rules |
| --- | --- | --- | --- |
| Workflow Coordinator | route-control-and-handoffs, shared-review-scorecard | custom/shared | route-control-policy, review-only-default-reviewers, frozen-draft-review-inputs, coordinator-non-authoring, multi-agent-registry-and-file-ownership |
| Brief Strategist | aws-style-technical-blog-standard, brief-strategy-and-outline | custom/shared + custom/specialized | audience-level-and-prerequisites, brief-strategist-owns-brief |
| Technical Writer | aws-style-technical-blog-standard, technical-drafting-and-revision | custom/shared + custom/specialized | audience-level-and-prerequisites, frozen-draft-review-inputs |
| Technical Reviewer | aws-style-technical-blog-standard, shared-review-scorecard, technical-correctness-review | custom/shared + custom/specialized | shared-scorecard-contract, reviewer-scope-separation, audience-level-and-prerequisites |
| Editorial & Audience Reviewer | aws-style-technical-blog-standard, shared-review-scorecard, editorial-and-audience-fit-review | custom/shared + custom/specialized | shared-scorecard-contract, reviewer-scope-separation, audience-level-and-prerequisites |
| Quality Judge | shared-review-scorecard, verdict-aggregation-and-revision-routing | custom/shared + custom/specialized | shared-scorecard-contract, frozen-draft-review-inputs, quality-judge-aggregation-only, audience-level-and-prerequisites |
| Publication Packager | aws-style-technical-blog-standard, publication-package-and-presentation-adaptation, slides | custom/shared + custom/specialized + installed reuse | publication-package-minimum, presentation-output-ownership, pptx-fallback-policy, publication-packager-target-fidelity, audience-level-and-prerequisites |
| Process Reviewer | route-control-and-handoffs, shared-review-scorecard, process-retrospective-audit | custom/shared + custom/specialized | process-reviewer-not-content-qa, multi-agent-registry-and-file-ownership, route-control-policy, shared-scorecard-contract |

## First Likely Runtime Or Conversion Mismatch

- Risk: a future Claude-compatible export may collapse `review_only` defaults, Publication Packager ownership, or `.pptx` fallback behavior into vague prose and lose their enforceable meaning.
- Mitigation: keep those constraints as named rules, repeat them in the mapping artifact, and avoid burying them only in agent prose.

## Planning Decision

- Reuse only one installed runtime skill directly: `slides` for editable `.pptx` generation owned by Publication Packager.
- Treat `blog-writing-guide` and other external writing skills as adaptation/reference material only; none cleanly match the required AWS-like developer-education style, shared scorecard, route-control model, and publication-package scope.
- Create custom shared skills for route control, house technical-blog standard, and shared review scoring.
- Create custom specialized skills for briefing, drafting, technical review, editorial review, verdict aggregation, publication packaging/presentation adaptation, and process retrospective.
