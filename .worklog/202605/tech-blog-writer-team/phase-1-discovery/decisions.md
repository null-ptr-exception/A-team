---
phase: 1
label: discovery
team: tech-blog-writer-team
---

# Decisions

## D1: Stay In Discovery

- Decision: Do not generate team artifacts yet.
- Rationale: The A-Team runtime requires explicit confirmation of objectives, scope, workflow, role coverage, delivery format, execution mode, and requirements summary before Planning or Generation.
- Evidence: `AGENTS.md`, `.agents/skills/a-team/SKILL.md`, `.codex/rules/conversation-protocol.md`.
- Downstream Impact: The next user-facing step should confirm format and execution mode before deeper workflow design.

## D2: Tentative Team Name

- Decision: Use `tech-blog-writer-team` as the team slug.
- Rationale: The user described a technical blog writer team and did not provide a name.
- Alternatives: `technical-content-team`, `blog-production-team`, or a product/org-specific name.
- Downstream Impact: Final generated output path will be `teams/tech-blog-writer-team/`.

## D3: Delivery Format

- Decision: Generate a dual-format team.
- Rationale: The user selected `dual-format`.
- Evidence: User confirmation in discovery.
- Downstream Impact: Generation must keep Codex-native artifacts canonical while including conversion-ready mapping artifacts for the alternate format.

## D4: Execution Mode

- Decision: Design the team as a multi-agent workflow.
- Rationale: The user selected `multi-agent`, and the requested workflow has separable stages that can be optionally run.
- Evidence: User confirmation in discovery and initial request for optional ideation, drafting, technical review, writing review, and PR/marketing review.
- Downstream Impact: Planning must include explicit agent registry, handoff contracts, optional stage triggers, and routing rules.

## D5: Publication Packager Included

- Decision: Include `Publication Packager` as a core downstream role.
- Rationale: The user explicitly wants the role and wants outputs beyond the article body.
- Evidence: User confirmation in discovery.
- Downstream Impact: Role design must include final packaging outputs for Markdown publication metadata and derivative presentation/prompt artifacts.

## D6: Presentation Outputs Are Optional Targets

- Decision: Support prompt-only, deck content, and actual deck artifact generation as independently selectable output targets.
- Rationale: The user wants all three capabilities available as different optional functions.
- Evidence: User confirmation in discovery.
- Downstream Impact: Planning must define Publication Packager routing rules, output contracts, and fallback behavior when actual deck tooling is unavailable.

## D7: Editorial Positioning

- Decision: Position the team for developer education and product engineering blog content, focused on software technology, architecture design, and best practices.
- Rationale: The user selected those two content modes and provided topical scope.
- Evidence: User confirmation in discovery and AWS technical blog reference.
- Downstream Impact: Role design and rubric planning should prioritize practical correctness, architectural tradeoffs, implementation clarity, evidence quality, and restrained marketing alignment.

## D8: AWS-Like Depth Model

- Decision: Use an AWS-like audience depth model: 100 foundational, 200 intermediate, 300 advanced, and 400 expert, with optional prerequisites.
- Rationale: The user accepted the AWS-like approach.
- Evidence: User confirmation in discovery and AWS blog references showing difficulty labels.
- Downstream Impact: Intake, drafting, review, and packaging outputs must carry level metadata and reviewers must judge level fit.

## D9: Optional Workflow Routes

- Decision: Support five selectable routes: `from_idea`, `from_brief`, `from_draft`, `review_only`, and `presentation_only`.
- Rationale: The user wants modular flows for starting from scratch, reviewing existing Markdown, modifying articles, and generating presentation outputs.
- Evidence: User accepted the proposed route set.
- Downstream Impact: The generated coordinator must route requests by input state and requested outputs, and each route must declare which agents are required or optional.

## D10: Shared Evaluation Method

- Decision: Use a shared 1-5 scorecard with blocking issues, non-blocking suggestions, evidence, revision instructions, confidence, and level-fit checks.
- Rationale: The user wants all evaluation to use one consistent method, and accepted the proposed scorecard.
- Evidence: User confirmation in discovery.
- Downstream Impact: Every reviewer must emit the same review schema, and the Quality Judge must aggregate scorecards into pass/fail and revision routing decisions.

## D11: Requirements Summary Confirmed

- Decision: Treat Discovery Summary v1 as the confirmed requirements baseline for role design.
- Rationale: The user explicitly confirmed the summary.
- Evidence: User confirmation in discovery.
- Downstream Impact: Phase 1 can proceed to role design and decision audit before Phase 2 planning.

## D12: Role Designer Recommendation Recorded

- Decision: Use the Role Designer recommendation preserved in `role-design.md` as the working role map.
- Rationale: The recommendation keeps role boundaries MECE while avoiding unnecessary fragmentation.
- Evidence: `Role Designer` specialist output from Phase 1, transcribed into `role-design.md`.
- Downstream Impact: Phase 2 planning must use the 8-agent role map, route matrix, handoff contracts, and file ownership boundaries.

## D13: Remaining Phase 2 Blockers Resolved

- Decision: Use `.pptx` as the canonical actual deck artifact target, with Gamma support as prompt/import text.
- Decision: Minimum publication package includes final Markdown, frontmatter, slug, title variants, excerpt, tags, SEO metadata, and OG/social copy.
- Decision: `review_only` defaults to both Technical Reviewer and Editorial & Audience Reviewer unless the user narrows scope.
- Rationale: The user accepted all three proposed defaults.
- Evidence: User confirmation in discovery.
- Downstream Impact: Phase 1 can proceed to decision audit; Phase 2 planning can rely on these defaults for skills, rules, and output contracts.

## D14: Route-Control Rules Deferred To Phase 2

- Decision: Carry route-entry criteria, skip authority, required/optional agents, and per-route handoff contracts as mandatory Phase 2 planning constraints.
- Rationale: The route set is confirmed, but route control belongs in reusable coordinator rules and skills rather than ad hoc discovery prose.
- Evidence: `role-design.md` route-to-role matrix and Decision Auditor BLOCK remediation.
- Downstream Impact: Skill Planner must include a route-control skill or rule and map it to Workflow Coordinator.

## D15: Publication Packager Owns Presentation Outputs

- Decision: Publication Packager is the default owner for prompt-only, deck-content, Gamma prompt/import text, and `.pptx` outputs.
- Rationale: The outputs are derived from one article source; splitting them now would add coordination overhead without real parallel value.
- Evidence: `role-design.md` granularity rationale and user confirmation that all three output levels should be optional capabilities.
- Downstream Impact: Phase 2 must plan output contracts and fallback behavior under Publication Packager unless concrete tooling constraints require a split.

## D16: Phase 1 Audit Passed With Notes

- Decision: Proceed to Phase 2 Planning.
- Rationale: Decision Auditor re-audit returned `PASS_WITH_NOTES` after the evidence-chain and role-design remediation.
- Evidence: `audit.md`.
- Downstream Impact: Phase 2 must keep the carry-forward constraints from `audit.md`: Codex-native canonical output, dual-format mapping, route-control rules, `review_only` default reviewers, Publication Packager ownership, `.pptx` canonical deck artifact, Gamma prompt/import text, and explicit fallback behavior.
