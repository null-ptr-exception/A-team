---
title: Open Input Register
team: oracle-sql-migration-team
---

# Open Input Register

## Semantic Drift Thresholds

- Needed per case: exception text/codes, null ordering, casting, date arithmetic, sequence behavior, transaction timing, rounding, collation, timezone.
- Safe default: no semantic drift accepted unless recorded as `accepted-risk` by system owner and DBA where database behavior is involved.
- Missing impact: case cannot be marked `production-ready`.

## Production Validation Access Envelope

- Confirmed boundary: read-only only.
- Needed per case: approved read-only replica, masked clone, shadow query stream, sampled compare, or approved source.
- Safe default: no direct production primary access and no stored credentials in artifacts.
- Missing impact: produce scripts and plan, but mark production validation evidence incomplete.

## Rollback / Cutover Model And SLO

- Needed per case: cutover model, rollback owner, rollback time objective, data repair policy, approval workflow.
- Safe default: generate scripts and runbook only; do not execute cutover.
- Missing impact: package may reach `functional-ready`, not `production-ready`.

## Target Version And Extension Policy

- Needed per case: exact engine version, allowed extensions, compatibility layers, connector constraints, MariaDB `sql_mode`.
- Safe default: assume no optional extension or compatibility layer.
- Missing impact: feasibility/preliminary output only.
