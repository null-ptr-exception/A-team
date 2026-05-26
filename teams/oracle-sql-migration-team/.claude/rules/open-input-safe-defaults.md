---
name: Open Input Safe Defaults
description: Carry unresolved case inputs with safe defaults and readiness downgrades
---

# Open Input Safe Defaults

## Applicability

Applies to case intake, validation, and production-ready decisions.

## Rule Content

- Track semantic drift thresholds, production validation access, rollback/cutover model, and target version/extensions per case.
- Missing target version prevents `production-ready`.
- Missing drift thresholds means no drift is accepted unless recorded as `accepted-risk`.
- Missing production-adjacent access means validation scripts can be produced but evidence is incomplete.
- Missing rollback/cutover model prevents `production-ready`.

## Violation Determination

- A missing open input is silently assumed.
- A case is marked `production-ready` despite missing required open inputs.
