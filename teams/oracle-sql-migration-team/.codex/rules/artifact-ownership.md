---
name: Artifact Ownership
description: Prevent parallel write conflicts and preserve decomposable case outputs
---

# Artifact Ownership

## Applicability

Applies to all generated artifacts under `cases/{case-id}/`.

## Rule Content

- `migration-coordinator` owns `coordination/`.
- `migration-coordinator` owns `coordination/data-inventory.md`, `coordination/conversion-registry.md`, and any case-level destructive SQL approval register.
- `process-reviewer` owns `process-review/`.
- `oracle-parser-graph-analyst` owns `analysis/oracle/`, including `source-name-map.md`.
- Target specialists own only their selected `targets/{engine}/rewrite/`.
- Target specialists own `targets/{engine}/rewrite/destructive-statements-needing-approval.sql` when destructive SQL is proposed for the selected target.
- `semantic-validation-engineer` owns `validation/semantic/`, including `validation-plan.md`, `validation-prerequisites.md`, and `row-count-reconciliation.md`.
- `performance-regression-reviewer` owns `validation/performance/`.
- `production-safety-engineer` owns `release/`.
- `runtime-package-integrator` owns `package/` and `mappings/`.
- `migration-knowledge-curator` owns `knowledge/`.

## Violation Determination

- Two agents write the same artifact path in parallel.
- A non-selected target specialist writes rewrite artifacts for the case.
- A rewrite specialist edits `source-name-map.md` instead of requesting a source-analysis update.
- A validation agent edits `conversion-registry.md` directly instead of requesting a coordinator update.
