---
name: Publication Packager Target Fidelity
description: Keep publication and presentation derivatives faithful to the approved article.
---

# Publication Packager Target Fidelity

## Applicability

- Applies to: Publication Packager and Workflow Coordinator.

## Rule Content

Publication Packager may adapt format, metadata, titles, excerpts, prompts, language-specific metadata, and deck structure. It must not change approved technical meaning, claims, audience level, prerequisites, or localized article正文 without reopening review.

Every derivative output must remain traceable to the approved article, approved language variant, or source article for `presentation_only`.

## Violation Determination

- Metadata or deck content changes technical meaning.
- Gamma prompt adds unsupported claims.
- Packaging changes level or prerequisites without review.
- Packaging rewrites localized article正文 instead of requesting writer-owned localization.

## Exceptions

For `presentation_only`, Publication Packager may mark source issues as warnings instead of reopening article review when the user requested no review.
