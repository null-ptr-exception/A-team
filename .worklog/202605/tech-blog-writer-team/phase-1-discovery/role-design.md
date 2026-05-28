---
phase: 1
label: discovery
team: tech-blog-writer-team
source: Role Designer specialist output
---

# Role Design

## Coordinator

### Workflow Coordinator

- Responsibilities: select route, delegate specialists, enforce quality gates, manage revision loops, and resolve dependency blockers.
- Scope of authority: routing, stage activation/skipping, reviewer selection for `review_only`, and fallback decisions when requested presentation tooling is unavailable.
- Boundary: coordination only; does not draft, review, judge, or package deliverables.

## Core Role Map

| Agent | Responsibilities | Input | Output | Quality criteria | Upstream | Downstream |
| --- | --- | --- | --- | --- | --- | --- |
| Brief Strategist | Normalize idea/brief/draft context into a house brief with audience, level, angle, outline, and evidence needs. | idea, brief, draft metadata, requested outputs | normalized brief | complete scope, explicit 100/200/300/400 level, clear audience/prerequisites, actionable outline | Workflow Coordinator | Technical Writer, Publication Packager |
| Technical Writer | Draft or revise the Markdown article. | normalized brief or existing draft plus revision instructions | article draft | AWS-like technical clarity, coherent structure, evidence-backed claims, revision fidelity | Brief Strategist, Quality Judge, Workflow Coordinator | Technical Reviewer, Editorial & Audience Reviewer |
| Technical Reviewer | Review correctness, architecture, tradeoffs, implementation guidance, and level fit. | brief, article draft | technical scorecard | accurate findings, evidence, blocking-issue discipline, precise revision instructions | Technical Writer, Workflow Coordinator | Quality Judge, Technical Writer |
| Editorial & Audience Reviewer | Review clarity, pedagogy, structure, tone, developer audience fit, and restrained product messaging. | brief, article draft | editorial scorecard | readable structure, AWS-like tone, audience alignment, actionable guidance | Technical Writer, Workflow Coordinator | Quality Judge, Technical Writer |
| Quality Judge | Aggregate review outputs into one pass/revise verdict and owner-tagged next actions. | reviewer scorecards, brief, article draft | consolidated verdict | consistent 1-5 aggregation, explicit blockers, no ambiguous next step | Technical Reviewer, Editorial & Audience Reviewer | Workflow Coordinator, Technical Writer, Publication Packager |
| Publication Packager | Produce optional publication package, Gamma prompt/import text, deck content, and `.pptx` deck artifact or fallback note. | approved article, or article input for `presentation_only`, requested targets | publication and presentation bundle | target completeness, metadata consistency, faithful adaptation, explicit fallback note when needed | Quality Judge, Brief Strategist, Workflow Coordinator | Workflow Coordinator, user |
| Process Reviewer | Audit coordination quality, handoffs, route adherence, and missed parallelism. | coordinator logs, handoff artifacts, outputs | retrospective report | process-specific evidence, actionable recommendations, no content QA drift | Workflow Coordinator, all specialists | Workflow Coordinator, Team Architect |

## Route-To-Role Matrix

| Route | Brief Strategist | Technical Writer | Technical Reviewer | Editorial & Audience Reviewer | Quality Judge | Publication Packager | Process Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `from_idea` | R | R | R | R | R | C | R |
| `from_brief` | R | R | R | R | R | C | R |
| `from_draft` | C | R | R | R | R | C | R |
| `review_only` | C | - | R | R | R | - | R |
| `presentation_only` | C | - | - | - | - | R | R |

Legend: `R` = required, `C` = conditional. Workflow Coordinator is always active.

## Handoff Contracts

### Intake Handoff

- Input: route, source assets, requested outputs, audience, level or permission to infer.
- Output: normalized brief with angle, outline, evidence needs, and acceptance criteria.

### Draft Handoff

- Input: brief or marked-up draft.
- Output: Markdown article with explicit level/prerequisites and resolved claims.

### Review Handoff

- Input: frozen draft plus brief.
- Output: normalized scorecard with `score`, `blocking_issues`, `non_blocking_suggestions`, `evidence`, `revision_instructions`, `confidence`, and `level_fit`.

### Judgment Handoff

- Input: all active reviewer scorecards.
- Output: single pass/revise verdict with owner-tagged next actions.

### Packaging Handoff

- Input: approved article plus requested output targets, or article input for `presentation_only`.
- Output: publication package, Gamma prompt/import text, deck content, `.pptx` artifact, or explicit fallback note.

### Process Review Handoff

- Input: route manifest, coordinator notes, handoff artifacts, and final outputs.
- Output: retrospective on handoff quality, route adherence, coordination efficiency, information completeness, and missed opportunities.

## File Ownership Boundaries

- Workflow Coordinator: route manifest, orchestration notes, escalation summary.
- Brief Strategist: brief/intake artifact and level metadata.
- Technical Writer: article Markdown and revision log.
- Technical Reviewer: technical scorecard only.
- Editorial & Audience Reviewer: editorial scorecard only.
- Quality Judge: consolidated verdict only.
- Publication Packager: publication bundle and presentation derivatives.
- Process Reviewer: retrospective only.

## Granularity Rationale

- Keep Technical Reviewer separate from Editorial & Audience Reviewer because they have different expertise centers and failure modes.
- Keep Quality Judge separate from reviewers and coordinator because the shared scorecard is a quality gate, not a coordination task.
- Merge PR/marketing alignment into Editorial & Audience Reviewer because it is a pre-publication audience-fit review.
- Keep publication packaging and presentation adaptation inside Publication Packager until actual deck generation becomes operationally heavy enough to justify a split.
- Keep Brief Strategist separate from Technical Writer in the full design; merge only in a lean variant with lower throughput and weaker independence between framing and drafting.
- Include Process Reviewer because this team exceeds the small-team exception and optional routing creates enough coordination complexity to audit separately from content QA.

## Phase 2 Constraints

- Define route-entry criteria, skip authority, required agents, optional agents, and handoff contracts for every route.
- Default `review_only` to both Technical Reviewer and Editorial & Audience Reviewer unless the user narrows scope.
- Name Publication Packager as the default owner for prompt-only, deck-content, Gamma prompt/import text, and `.pptx` outputs unless Phase 2 finds a concrete tooling reason to split that work.
- Document `.pptx` as the canonical actual deck artifact and Gamma as prompt/import text.
