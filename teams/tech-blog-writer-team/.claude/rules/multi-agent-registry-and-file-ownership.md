---
name: Multi Agent Registry And File Ownership
description: Require project-local Codex registry paths and non-overlapping artifact ownership.
---

# Multi Agent Registry And File Ownership

## Applicability

- Applies to: Workflow Coordinator, all specialists, and generated runtime config.

## Rule Content

The team runtime must use project-local `.codex/config.toml` with agent `config_file` paths resolved relative to `.codex/`. Standard team-local agent paths must be written as `../agents/...`.

Parallel work must keep artifact ownership non-overlapping:

- Brief Strategist owns brief artifacts.
- Technical Writer owns article drafts and revision logs.
- Reviewers own scorecards.
- Quality Judge owns consolidated verdicts.
- Publication Packager owns publication and presentation bundles.
- Process Reviewer owns retrospectives.

## Violation Determination

- A registry path resolves from project root instead of `.codex/`.
- A generated agent config is placed under `.codex/agents/`.
- Two specialists write the same artifact without coordinator mediation.

## Exceptions

Compatibility exports under `.claude/` may use Markdown prompt files when marked non-canonical.
