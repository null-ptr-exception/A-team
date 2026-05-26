---
title: Oracle SQL Migration Team Phase 2 Findings
phase: planning
---

# Findings

## Current Knowns

- Phase 1 Discovery is confirmed and audit remediation has `PASS` status.
- Phase 2 must plan shared skills, specialist skills, hard rules, AGENTS.md allocation, dual-format mapping retention, and agent-skill-rule mapping.
- The generated team must be self-contained under `teams/oracle-sql-migration-team/`.
- Planning must preserve Phase 1 open-input register and target feasibility matrix.

## Planning Risks

- Duplicating workflow prose across every agent instead of extracting shared skills/rules.
- Treating Trino as a full procedural migration target.
- Encoding parser/tool choices too tightly instead of making the parser adapter pluggable.
- Letting lessons learned automatically become rewrite rules without evidence-state promotion.
- Leaking Claude-only mechanisms into canonical Codex-native skills.

## External Discovery Findings

- No installed skill directly handles Oracle SQL/PLSQL migration, target-specific database rewrite, source-behavior test generation, or read-only production validation.
- Local reusable skills are useful for generation quality and process control: Prompt Patterns, MD Generation Standard, Quality Validation, Team Topology Analysis, and Continuous Learning V2.
- External tooling is useful as reference or optional adapter only. SQLFluff can inform dialect linting, Ora2Pg can inform Oracle-to-PostgreSQL conversion, AWS SCT and AWS DMS can inform assessment and validation, ANTLR grammars-v4 and Tree-sitter can inform parser adapter contracts.
- Generated team should remain vendor/tool neutral and pluggable because the targets include PostgreSQL, Trino, and MariaDB, and because Oracle PL/SQL/package coverage varies by tool.
