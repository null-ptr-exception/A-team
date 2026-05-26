---
name: Artifact Ownership
description: Prevent parallel write conflicts and preserve decomposable case outputs
---

# Artifact Ownership

## Applicability

Applies to all generated artifacts under `cases/{case-id}/`.

## Rule Content

- `migration-coordinator` owns `coordination/`.
- `process-reviewer` owns `process-review/`.
- `oracle-parser-graph-analyst` owns `analysis/oracle/`.
- Target specialists own only their selected `targets/{engine}/rewrite/`.
- `semantic-validation-engineer` owns `validation/semantic/`.
- `performance-regression-reviewer` owns `validation/performance/`.
- `production-safety-engineer` owns `release/`.
- `runtime-package-integrator` owns `package/` and `mappings/`.
- `migration-knowledge-curator` owns `knowledge/`.

## Violation Determination

- Two agents write the same artifact path in parallel.
- A non-selected target specialist writes rewrite artifacts for the case.
