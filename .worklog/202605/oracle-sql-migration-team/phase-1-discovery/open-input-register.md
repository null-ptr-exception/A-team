---
title: Oracle SQL Migration Team Open Input Register
phase: discovery
status: active
---

# Open Input Register

These inputs do not block Phase 1. They must be requested per migration case or carried as safe defaults.

## Semantic Drift Thresholds

- Status: open per case.
- Needed input: acceptable differences for exception text/codes, null ordering, implicit casting, date arithmetic, sequence behavior, transaction timing, rounding, collation, and timezone behavior.
- Safe default: no semantic drift is accepted unless explicitly recorded as `accepted-risk` by the system owner and, where database behavior is involved, DBA.
- Impact if missing: semantic validation can report differences but cannot mark the case `production-ready`.

## Production Validation Access Envelope

- Status: partially confirmed.
- Confirmed boundary: read-only validation only; production writes are out of scope.
- Needed input: approved source of production-adjacent data or traffic: read-only replica, masked clone, shadow query stream, sampled compare, or other approved source.
- Safe default: no direct production primary writes, no stored credentials in generated artifacts, and no production-adjacent validation unless the user supplies approved read-only access externally.
- Impact if missing: produce validation plan and scripts, but mark read-only production validation evidence incomplete.

## Rollback / Cutover Model And SLO

- Status: open per case.
- Needed input: cutover model, rollback owner, rollback time objective, data repair policy, and approval workflow.
- Safe default: generated team produces migration/rollback scripts and runbook only; it does not execute cutover or production writes.
- Impact if missing: package may reach `functional-ready`, but cannot reach `production-ready` go/no-go.

## Target Version And Extension Policy

- Status: open per case.
- Needed input: target engine, exact version, allowed extensions, compatibility layers, connector constraints, and MariaDB `sql_mode` where applicable.
- Safe default: no optional extension or compatibility layer is assumed. Missing target version downgrades the case to feasibility/preliminary output only.
- Impact if missing: no production-ready migration package.
