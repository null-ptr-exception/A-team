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

When multiple language variants are requested, each approved language variant must have its own publication metadata set. A multilingual package must also include language codes and source/alternate relationships such as `translation_of`, `canonical_url`, and alternate language URLs when known.

Publication Packager must mark omitted optional derivative outputs separately from missing required publication package fields.

## Violation Determination

- Any required publication package field is missing.
- Derivative presentation output is used to mask an incomplete publication package.
- Metadata contradicts the approved article.
- Multilingual metadata mixes language variants or omits required source/alternate relationships.

## Exceptions

If the user requests only `presentation_only`, the publication package is not required unless explicitly requested.
