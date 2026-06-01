---
title: Tech Blog Writer Team Claude Compatibility
team: tech-blog-writer-team
canonical_source: AGENTS.md
---

# Tech Blog Writer Team

This is a Claude-compatible export for the `tech-blog-writer-team` package. The canonical authored runtime is Codex-native.

Use `AGENTS.md`, `.codex/config.toml`, `agents/**/*.toml`, `.codex/rules/`, `.codex/skills/`, and `.agents/skills/` as the source of truth. Files under `.claude/` preserve compatibility intent and should be regenerated from the Codex package if the team changes.

## Purpose

Produce, review, revise, localize, package, and repurpose AWS-like technical blog articles for developer education and product engineering audiences.

## Routes

- `from_idea`
- `from_brief`
- `from_draft`
- `review_only`
- `presentation_only`

## Required Quality Model

Every article and derivative output preserves the declared `100/200/300/400` level and prerequisites. Active reviewers use the shared scorecard with scores, blocking issues, non-blocking suggestions, evidence, revision instructions, confidence, level fit, and contextual coherence when editorial review is active.

When `english_article` is requested, Technical Writer produces the English Markdown variant before packaging. Publication Packager packages approved language variants and must not translate article body text during metadata packaging.

English localization should read like native AWS-like technical English, not literal translation. Editorial review should flag translation smell, register drift, awkward hedging, and source-language idiom transfer, and score `native_register_fit`.

## Compatibility Notes

Codex agent TOML registry metadata has no exact Claude equivalent. See `.claude/settings.intent.md` and `.codex/docs/format-mapping.md` for mapping details.
