---
name: Source Behavior Testing
description: Generate tests from Oracle source behavior before production-adjacent validation
---

# Source Behavior Testing

## Users

- semantic-validation-engineer
- oracle-parser-graph-analyst
- target rewrite specialists

## Core Knowledge

Tests are derived from original Oracle behavior, not from the target rewrite. Oracle baseline execution must precede target comparison and read-only production validation.

Validation execution must be plan-first. A human must be able to review what SQL will run, what data pattern is required, whether seed data is needed, and whether row counts match before the team runs target validation.

## Workflow

1. Produce `validation-plan.md` with test cases for result sets, output parameters, side effects, exceptions, transaction boundaries, and row-count checks.
2. Produce `validation-prerequisites.md` with required data patterns, missing fixtures, seed-data needs, approval requirements, and destructive-statement checks.
3. Wait for human review before executing validation SQL unless the coordinator explicitly marks the case `plan-only`.
4. Run or document Oracle baseline on an approved source or clone.
5. Adapt tests for the selected target engine.
6. Compare Oracle baseline to target results and record `row-count-reconciliation.md`.
7. Record accepted risks separately from passing tests.

## Example

If Oracle raises a specific exception for invalid input, target behavior must either match, be explicitly mapped, or be recorded as accepted risk.

If an UPDATE validation case requires rows with status `PENDING` but no such rows exist, write the required seed fixture or data request in `validation-prerequisites.md`; do not silently skip the test or run a destructive setup.
