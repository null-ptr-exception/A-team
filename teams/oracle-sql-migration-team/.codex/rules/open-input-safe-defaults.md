---
name: Open Input Safe Defaults
description: Carry unresolved case inputs with safe defaults and readiness downgrades
---

# Open Input Safe Defaults

## Applicability

Applies to case intake, validation, and production-ready decisions.

## Rule Content

- Track semantic drift thresholds, production validation access, rollback/cutover model, target version/extensions, source and target row-count access, existing target-object inventory, validation-plan approver, and destructive SQL approver per case.
- Missing target version prevents `production-ready`.
- Missing drift thresholds means no drift is accepted unless recorded as `accepted-risk`.
- Missing source or target row-count access prevents validation execution unless the coordinator records a plan-only exception and the case remains below `production-ready`.
- Missing existing target-object inventory requires rewrite specialists to mark conversion reuse as `unknown` and prevents claims that no duplicate rewrite occurred.
- Missing validation-plan approval prevents validation execution.
- Missing destructive SQL approver means destructive SQL can be drafted for review only, not executed or placed in a default executable script.
- Missing production-adjacent access means validation scripts can be produced but evidence is incomplete.
- Missing rollback/cutover model prevents `production-ready`.

## Violation Determination

- A missing open input is silently assumed.
- A case is marked `production-ready` despite missing required open inputs.
- Validation or destructive SQL execution proceeds while the required approver is unknown.
