---
name: Migration Lessons Curation
description: Capture and govern reusable Oracle migration lessons across cases
---

# Migration Lessons Curation

## Users

- migration-knowledge-curator
- process-reviewer
- migration-coordinator

## Core Knowledge

Lessons are evidence-bearing artifacts. They begin as `observed`, can become `validated`, may be `promoted`, and can be `deprecated`. They must not automatically become rewrite rules.

## Workflow

1. Capture failed and successful attempts from every loop.
2. Record target engine, target version, object type, source pattern, fix, evidence, and contraindications.
3. Store known failures and reusable patterns separately.
4. Promote only with evidence and scope.
5. Deprecate patterns when version or strategy changes.

## Example

A temp-table workaround for package state is only reusable for the same target class when transaction semantics and test evidence match.
