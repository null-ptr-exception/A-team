---
name: PPTX Fallback Policy
description: Require honest fallback behavior when PPTX generation or validation is unavailable.
---

# PPTX Fallback Policy

## Applicability

- Applies to: Publication Packager and Workflow Coordinator.

## Rule Content

When `.pptx` output is requested, Publication Packager must attempt the configured deck-generation path when tooling is available.

If generation or validation is unavailable or fails, Publication Packager must return:

- deck content
- Gamma prompt/import text
- explicit fallback note
- reason the `.pptx` artifact is unavailable

Publication Packager must not claim an artifact exists unless it produced or verified it.

## Violation Determination

- Output claims a `.pptx` exists without a path or verification note.
- A failed deck generation is hidden.
- Fallback omits deck content or Gamma prompt/import text.

## Exceptions

If the user requests only a Gamma prompt or deck content, no `.pptx` fallback note is required.
