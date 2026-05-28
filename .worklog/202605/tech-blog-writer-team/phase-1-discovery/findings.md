---
phase: 1
label: discovery
team: tech-blog-writer-team
---

# Findings

## Initial Requirement Shape

- The requested team is a modular technical blog production and review team.
- The workflow needs at least two entry modes:
  - start from an idea or blank page
  - start from an existing draft and run review/revision stages only
- The proposed role set spans distinct professional domains:
  - content ideation and angle selection
  - drafting
  - technical correctness review
  - technical writing and language review
  - PR/marketing alignment review
  - publication packaging and derivative content generation
- The shared evaluation method is a central design requirement, not a minor reporting preference.
- Markdown should be treated as a first-class input format.
- The final packaging workflow should support derivative outputs such as slide outlines/decks and Gamma AI prompts.
- Presentation outputs should be modeled as independently selectable targets rather than one fixed mode:
  - Gamma-ready prompt / presentation brief
  - slide-by-slide deck content
  - generated deck artifact when tooling is available
- Article positioning is now bounded to developer education and product engineering blog content.
- Primary subject matter is software technology, architecture design, and best practices.
- AWS-style reference implies a practical technical editorial standard:
  - problem/scenario-first framing
  - architecture and tradeoff explanation
  - implementation guidance where relevant
  - evidence-backed claims
  - clear audience difficulty level
  - restrained product/marketing tone
- Audience/depth labeling should follow an AWS-like model:
  - 100 foundational
  - 200 intermediate
  - 300 advanced
  - 400 expert
  - optional prerequisites when an article assumes prior knowledge
- Workflow routing should support five selectable routes:
  - `from_idea`: idea -> brief -> draft -> reviews -> revision -> package
  - `from_brief`: brief -> draft -> reviews -> revision -> package
  - `from_draft`: Markdown intake -> reviews -> revision -> package
  - `review_only`: Markdown intake -> selected reviews -> scorecard, without modifying the draft
  - `presentation_only`: Markdown/article input -> Gamma prompt, deck content, or deck artifact outputs
- Evaluation should use a shared 1-5 scorecard plus blocking/non-blocking issue classification.
- Review outputs should be normalized so the Quality Judge can aggregate them:
  - score
  - blocking issues
  - non-blocking suggestions
  - evidence
  - revision instructions
  - confidence
  - level fit

## Open Discovery Areas

- Delivery format is confirmed as `dual-format`.
- Execution mode is confirmed as `multi-agent`.
- Team slug `tech-blog-writer-team` is accepted.
- Article scope is partly bounded: target audience is developer/practitioner-oriented, topics are software technology, architecture design, and best practices, and style should resemble AWS technical blogs.
- Audience depth model is bounded to AWS-like 100/200/300/400 levels.
- Optional workflow controls must be finalized in Phase 2 as route-control rules: route-entry criteria, skip authority, required agents, optional agents, and handoff contracts for every route.
- Consistent evaluation method is bounded to a shared 1-5 scorecard with blocking issues, evidence, revision instructions, confidence, and level-fit checks.
- Derivative output scope is bounded: prompt-only, deck content, Gamma prompt/import text, and `.pptx` artifact outputs are optional capabilities; tooling fallback behavior must be documented in Phase 2.
- Confirmed requirements are sufficient for Phase 1 role design.
- Role Designer recommends a balanced 8-agent core:
  - Workflow Coordinator
  - Brief Strategist
  - Technical Writer
  - Technical Reviewer
  - Editorial & Audience Reviewer
  - Quality Judge
  - Publication Packager
  - Process Reviewer
- Role Designer recommends merging PR/marketing alignment into `Editorial & Audience Reviewer` because it is a pre-publication audience-fit review.
- Role Designer recommends keeping presentation adaptation inside `Publication Packager` for now, because splitting Gamma prompt, deck content, and deck artifact into separate roles would create coordination overhead around one source article.
- Role Designer recommends a dedicated `Process Reviewer` because the team exceeds the small-team exception and optional routing creates enough process complexity to audit separately from content QA.
- Role Designer route-to-role matrix and handoff contracts are preserved in `role-design.md`.
- Publication Packager is the default owner for prompt-only, deck-content, Gamma prompt/import text, and `.pptx` outputs unless Phase 2 finds a concrete tooling reason to split that work.
- Phase 2 blockers from Role Designer:
  - canonical actual deck target is confirmed as `.pptx`
  - minimum publication package bundle is confirmed
  - `review_only` default reviewer behavior is confirmed as both review roles unless narrowed by the user
- Phase 1 discovery and role design are ready for decision audit.
