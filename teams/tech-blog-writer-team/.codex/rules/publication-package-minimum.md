---
name: Publication Package Minimum
description: Define the required fields for a complete publication package.
---

# Publication Package Minimum

## Applicability

- Applies to: Publication Packager and Workflow Coordinator.

## Rule Content

A publication package is complete only when it includes:

- final Markdown
- frontmatter
- slug
- title variants
- excerpt
- tags
- SEO metadata
- OG/social copy

Publication Packager must mark omitted optional derivative outputs separately from missing required publication package fields.

## Violation Determination

- Any required publication package field is missing.
- Derivative presentation output is used to mask an incomplete publication package.
- Metadata contradicts the approved article.

## Exceptions

If the user requests only `presentation_only`, the publication package is not required unless explicitly requested.
