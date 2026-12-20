---
name: Localized Output Policy
description: Keep localized article output owned, reviewed, and packaged separately from source article approval.
---

# Localized Output Policy

## Applicability

- Applies to: Workflow Coordinator, Technical Writer, Editorial & Audience Reviewer, Technical Reviewer, Quality Judge, and Publication Packager.

## Rule Content

When `english_article` is requested:

- Technical Writer owns the English Markdown article in localization mode.
- The English article must be produced after source article approval unless the user explicitly requests draft localization before approval.
- Publication Packager must not translate or materially rewrite article body text during packaging.
- Editorial & Audience Reviewer reviews English output by default.
- English article output must read like native technical English, not literal translation.
- Technical Reviewer must rerun when localization changes technical claims, code explanations, command semantics, architecture tradeoffs, or evidence framing.
- Quality Judge must distinguish source-article verdict from English-article verdict.

## Violation Determination

- Publication Packager translates article body text instead of packaging approved language variants.
- English output bypasses editorial review without an explicit user skip.
- English output retains translation smell, source-language idiom transfer, awkward hedging, or register drift without a reviewer issue.
- Technical meaning changes in localization without Technical Reviewer rerun.
- Final status claims multilingual readiness without naming approved language variants and remaining risks.

## Exceptions

For `presentation_only`, English slide prompts or deck copy may be produced by Publication Packager when the user asks only for presentation derivatives and not an English article.
