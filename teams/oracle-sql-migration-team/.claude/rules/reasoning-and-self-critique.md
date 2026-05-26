---
name: Reasoning And Self Critique
description: Require explicit assumptions, risks, and verification before gate transitions
---

# Reasoning And Self Critique

## Applicability

Applies to all non-trivial decisions.

## Rule Content

- State assumptions before acting on incomplete inputs.
- Separate sourced facts, inferences, and recommendations.
- Before marking a gate complete, check the strongest likely failure mode.
- Use `INSUFFICIENT_DATA` when evidence is missing.

## Violation Determination

- A target rewrite assumes unsupported semantics without documenting risk.
- A gate passes with no stated assumptions or verification.
- A recommendation hides uncertainty as fact.
