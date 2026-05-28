---
name: Presentation Output Ownership
description: Assign all article-derived presentation outputs to Publication Packager.
---

# Presentation Output Ownership

## Applicability

- Applies to: Workflow Coordinator and Publication Packager.

## Rule Content

Publication Packager owns:

- Gamma prompt/import text
- deck content
- `.pptx` artifact requests
- fallback notes for presentation outputs

Workflow Coordinator must not split this work unless a concrete tooling constraint is recorded.

## Violation Determination

- Another role changes presentation outputs without Publication Packager handoff.
- Gamma prompt, deck content, and `.pptx` outputs drift from each other.
- The work is split without a recorded tooling reason.

## Exceptions

Technical Writer may revise source article text before packaging when routed through Quality Judge.
