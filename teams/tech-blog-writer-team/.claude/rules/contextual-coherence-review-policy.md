---
name: Contextual Coherence Review Policy
description: Require editorial review to detect abrupt paragraphs, weak transitions, and sections disconnected from the article promise.
---

# Contextual Coherence Review Policy

## Applicability

- Applies to: Editorial & Audience Reviewer, Quality Judge, Technical Writer, Workflow Coordinator, and Process Reviewer.

## Rule Content

When Editorial & Audience Reviewer is active, the review must evaluate `contextual_coherence`.

The reviewer must check whether:

- each section follows from the article promise, brief, and previous section
- each paragraph has a clear reason to exist in its local context
- transitions explain why the article moves from one concept to the next
- examples, side notes, product mentions, and caveats are introduced before they appear
- no paragraph or section appears abruptly inserted from another article or unrelated thought

Severe contextual-coherence failures are blocking issues when they confuse the reader, break the article argument, or make the draft feel assembled from unrelated fragments.

## Violation Determination

- Editorial review omits `contextual_coherence`.
- Abrupt inserted paragraphs are treated only as optional polish when they block reader understanding.
- Quality Judge passes a draft despite unresolved contextual-coherence blockers.
- Technical Writer applies revisions that insert sections without connecting them to neighboring context.

## Exceptions

For `review_only`, contextual-coherence findings still apply, but Technical Writer does not revise unless the user later requests a revision pass.
