---
phase: 1
label: discovery
team: tech-blog-writer-team
---

# References

## User Statements

- User invoked `$A-Team` to design a tech blog writer team.
- User explicitly selected `dual-format`, `multi-agent`, and accepted `tech-blog-writer-team` as the team slug.
- Desired workflow may include idea generation, drafting, technical expert review, technical writing review, and PR/marketing review.
- Workflow stages must be optional: the user may start from zero or provide an existing article for downstream review and revision.
- All evaluations should use one consistent method.
- User wants `Publication Packager` included.
- User wants Markdown article input support and asks whether the team can also generate slide content or Gamma AI prompts from the article.
- User wants all three presentation output levels available as optional capabilities: prompt-only, deck content, and actual deck artifact generation.
- User selected developer education and product engineering blog positioning.
- User specified primary topics: software technology, architecture design, and best practices.
- User wants the style to be comparable to AWS technical blogs.
- User confirmed AWS-like audience/depth levels are acceptable.
- User accepted the proposed optional workflow routes, including `presentation_only`.
- User accepted a shared 1-5 scorecard with blocking issues as the consistent evaluation method.
- User confirmed Discovery Summary v1 as formal requirements.
- User confirmed the remaining Role Designer blocker decisions:
  - canonical actual deck target is `.pptx`
  - Gamma support remains prompt/import text
  - minimum publication package includes final Markdown, frontmatter, slug, title variants, excerpt, tags, SEO metadata, and OG/social copy
  - `review_only` defaults to both Technical Reviewer and Editorial & Audience Reviewer unless the user narrows scope

## External References

- AWS Architecture Blog welcome page: https://aws.amazon.com/blogs/architecture/welcome-to-the-aws-architecture-blog/
  - Describes the blog as deeper than documentation or announcements, with technical details for customers building highly available applications and services on AWS.
- AWS Architecture Blog Best Practices category: https://aws.amazon.com/blogs/architecture/category/post-types/best-practices/
  - Current examples combine best-practice guidance, architecture decisions, technical how-to posts, thought leadership, and audience difficulty labels such as Intermediate, Advanced, and Expert.
- AWS Developer Tools Blog Best Practices category: https://aws.amazon.com/blogs/developer/category/post-types/best-practices/
  - Examples use categories such as Best Practices, How-To, Architecture, Technical How-to, and difficulty levels such as Foundational and Advanced.

## Project References

- `AGENTS.md`: A-Team runtime contract, output under `teams/{team-name}/`, discovery must confirm objectives, scope, workflow, role coverage, output format preference, and requirements summary.
- `.agents/skills/a-team/SKILL.md`: A-Team entry skill, new teams must not bypass Discovery.
- `.codex/agents/team-architect.md`: coordinator playbook, phase order, worklog requirement, generated Codex-native package expectations.
- `.agents/skills/structured-interview/SKILL.md`: staged discovery method and confirmation requirement.
- `.agents/skills/role-decomposition/SKILL.md`: MECE role decomposition guidance.
- `.codex/rules/conversation-protocol.md`: one direction per response and delivery format confirmation requirements.
- `.codex/rules/worklog.md`: phase evidence chain requirements.
- `.agents/skills/granularity-calibration/SKILL.md`: checks whether role splits are too coarse, too fine, or balanced.
- `.codex/rules/reviewer-mandate.md`: generated teams must include a process reviewer unless small-team exception applies.
- `.codex/rules/context-isolation.md`: Codex-native teams should use subagent isolation and summary handoffs, not Claude `context: fork`.

## Runtime Notes

- Multi-agent delegation tools are available in this runtime.
- Delegation will be used after the immediate discovery blockers are resolved and when a specialist task can materially advance the design.
- Role Designer dispatch: asked registered `Role Designer` specialist to produce role map, route-to-role matrix, handoff contracts, granularity risks, and blockers using Phase 1 worklog files.
- Role Designer output preserved in `role-design.md`.
- Decision Auditor dispatch planned: audit Phase 1 decisions for evidence quality, traceability, role-boundary soundness, and readiness for Phase 2 planning.
- First Decision Auditor result preserved in `audit.md` with `BLOCK` verdict due to missing explicit evidence references and missing preserved Role Designer artifacts.
