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

## Workflow

1. Define test cases for result sets, output parameters, side effects, exceptions, and transaction boundaries.
2. Run or document Oracle baseline on an approved source or clone.
3. Adapt tests for the selected target engine.
4. Compare Oracle baseline to target results.
5. Record accepted risks separately from passing tests.

## Example

If Oracle raises a specific exception for invalid input, target behavior must either match, be explicitly mapped, or be recorded as accepted risk.
