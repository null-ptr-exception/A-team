---
title: Oracle SQL Migration Team Phase 1 References
phase: discovery
---

# References

## User Statements

- 2026-05-26: User invoked `$A-Team` and requested a team for rewriting and migrating Oracle SQL, stored procedures, and packages to PostgreSQL, Trino, or MariaDB SQL syntax, with validation in a production environment.
- 2026-05-26: User selected `dual-format` delivery.
- 2026-05-26: User selected read-only production validation: production replica, shadow query, or sampled compare; no production writes.
- 2026-05-26: User selected deliverable depth `migration package`, including rewrite/review artifacts and executable validation package, but requested a decomposable design so each layer can be used independently.
- 2026-05-26: User confirmed target-engine model: each migration case selects one target engine, while the team supports PostgreSQL, Trino, and MariaDB conversion paths.
- 2026-05-26: User selected `multi-agent` execution mode.
- 2026-05-26: User selected success standard `production-ready`: semantic equivalence, performance threshold, read-only production validation, and rollback/runbook completeness.
- 2026-05-26: User selected first-version scope `DB migration scope`: DDL/schema, view, index, sequence/synonym, stored procedure/package, and related database objects. Scheduler jobs, ETL SQL, and batch orchestration should be optional/TODO for later extension.
- 2026-05-26: User has no current fixed target versions for PostgreSQL, MariaDB, or Trino.
- 2026-05-26: User accepted the recommended human approval model: DBA and system owner as hard gates; security/release approver as optional checklist.
- 2026-05-26: User accepted team name and self-contained output path: `teams/oracle-sql-migration-team/`.
- 2026-05-26: User asked how the team changes if AST parser, dependency graph, tests, and validation are added as explicit needs.
- 2026-05-26: User asked whether the agent team has a feedback loop mechanism.
- 2026-05-26: User stated that performance should not block initial validation; the workflow should first make the migration runnable, then tune for production readiness.
- 2026-05-26: User asked for a lessons learned module that records wrong fixes and correct fixes from each migration case for future reference.
- 2026-05-26: User asked whether complex SQL decomposition should be a separate role or mixed into an existing role.
- 2026-05-26: User confirmed that before production DB difference validation, source SQL should drive test-case generation and those tests must pass first.
- 2026-05-26: User asked whether the three-attempt repair loop applies per stage, and clarified that AI should retry auto-fixable issues while human intervention should handle semantic/business/safety decisions.
- 2026-05-26: User asked whether AI restarts after human intervention or hints. Decision direction: preserve checkpoints and resume incrementally from the latest valid stage.
- 2026-05-26: User confirmed the full V3 summary with `ok`. That summary included mandatory AST parsing/dependency graph/test artifacts, source-behavior test gate, per-loop retry policy, checkpointed incremental resume, and the lessons learned module.

## Project Runtime References

- `AGENTS.md`: A-Team runtime contract, Codex-native output requirement, discovery gates, worklog requirements, and generated team output path.
- `.codex/agents/team-architect.md`: coordinator workflow, Phase 1 discovery goals, specialist delegation expectations, generated team structure.
- `.agents/skills/a-team/SKILL.md`: A-Team entry skill and discovery requirements.
- `.agents/skills/structured-interview/SKILL.md`: staged discovery method.
- `.agents/skills/role-decomposition/SKILL.md`: MECE role decomposition framework.
- `.agents/skills/granularity-calibration/SKILL.md`: role granularity checks.
- `.codex/rules/worklog.md`: evidence chain requirements.
- `.codex/rules/context-isolation.md`: subagent isolation and Codex-native/Claude-compatible boundary rules.
- `.worklog/202605/oracle-sql-migration-team/phase-1-discovery/open-input-register.md`: active unresolved per-case inputs and safe defaults.
- `.worklog/202605/oracle-sql-migration-team/phase-1-discovery/target-feasibility-matrix.md`: object-type-by-target feasibility constraints.

## External Domain References

- Pending domain research on Oracle-to-PostgreSQL/Trino/MariaDB rewrite practices, stored procedure/package migration constraints, and production validation patterns.

## 2026-05-26 Domain Research Sidecar Sources

### Oracle PL/SQL semantics

- [Oracle Database 19c PL/SQL Packages](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-packages.html)
  Authority: official vendor docs. Recency: current supported docs. Applicability: high for package structure, instantiation, state, initialization.
- [Oracle Database 19c Package State](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/package-state.html)
  Authority: official vendor docs. Recency: current supported docs. Applicability: high for session-persistent package state and ORA-04068 behavior.
- [Oracle Database 19c Package Instantiation and Initialization](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/package-instantiation-and-initialization.html)
  Authority: official vendor docs. Recency: current supported docs. Applicability: high for session-local instantiation and init sections.
- [Oracle Database 19c SERIALLY_REUSABLE Packages](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/serially_reusable-packages.html)
  Authority: official vendor docs. Recency: current supported docs. Applicability: medium-high for state-lifetime edge cases that affect migration feasibility.
- [Oracle Database 19c Overloaded Subprograms](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/overloaded-subprograms.html)
  Authority: official vendor docs. Recency: current supported docs. Applicability: high for overload resolution constraints.
- [Oracle Database 26c AUTONOMOUS_TRANSACTION Pragma](https://docs.oracle.com/en/database/oracle/oracle-database/26/lnpls/AUTONOMOUS_TRANSACTION-pragma.html)
  Authority: official vendor docs. Recency: current docs. Applicability: high for detecting routines that need special handling.
- [Oracle Database 26c Autonomous Transactions](https://docs.oracle.com/en/database/oracle/oracle-database/26/lnpls/autonomous-transactions.html)
  Authority: official vendor docs. Recency: current docs. Applicability: high for independent commit/rollback semantics and trigger behavior.
- [Oracle Database 19c DBMS_XPLAN](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_XPLAN.html)
  Authority: official vendor docs. Recency: current supported docs. Applicability: medium-high for source-plan and runtime-stat baseline capture.

### PostgreSQL PL/pgSQL migration concerns

- [PostgreSQL 18 PL/pgSQL Transaction Management](https://www.postgresql.org/docs/current/plpgsql-transactions.html)
  Authority: official project docs. Recency: current docs. Applicability: high for procedure transaction control, savepoint gaps, cursor loop caveats.
- [PostgreSQL 15 CALL](https://www.postgresql.org/docs/15/sql-call.html)
  Authority: official project docs. Recency: supported docs. Applicability: high for CALL behavior and top-level transaction restrictions.
- [PostgreSQL 18 PL/pgSQL Control Structures](https://www.postgresql.org/docs/current/plpgsql-control-structures.html)
  Authority: official project docs. Recency: current docs. Applicability: high for OUT parameter handling and exception semantics.
- [PostgreSQL 18 PL/pgSQL Basic Statements](https://www.postgresql.org/docs/current/plpgsql-statements.html)
  Authority: official project docs. Recency: current docs. Applicability: medium-high for dynamic SQL and plan caching behavior.
- [PostgreSQL 18 Schemas](https://www.postgresql.org/docs/17/ddl-schemas.html)
  Authority: official project docs. Recency: supported docs. Applicability: medium-high for schema namespace remapping and search_path risk.
- [PostgreSQL 16 pg_stat_statements](https://www.postgresql.org/docs/16/pgstatstatements.html)
  Authority: official project docs. Recency: supported docs. Applicability: high for execution/planning/IO/WAL baseline metrics.

### Trino target constraints

- [Trino 481 CALL](https://trino.io/docs/current/sql/call.html)
  Authority: official project docs. Recency: current docs. Applicability: high for connector-defined procedure limitations.
- [Trino 481 SQL user-defined functions](https://trino.io/docs/current/udf/sql.html)
  Authority: official project docs. Recency: current docs. Applicability: high for routine capability and explicit limitations.
- [Trino 481 SQL statement support](https://trino.io/docs/current/language/sql-support.html)
  Authority: official project docs. Recency: current docs. Applicability: high for connector variability and transaction support limits.
- [Trino 481 EXPLAIN ANALYZE](https://trino.io/docs/current/sql/explain-analyze.html)
  Authority: official project docs. Recency: current docs. Applicability: medium-high for runtime-plan validation.
- [Trino 481 Table statistics](https://trino.io/docs/current/optimizer/statistics.html)
  Authority: official project docs. Recency: current docs. Applicability: medium-high for performance-regression analysis.

### MariaDB target constraints

- [MariaDB SQL_MODE=ORACLE](https://mariadb.com/docs/release-notes/community-server/about/compatibility-and-differences/sql_modeoracle)
  Authority: official vendor docs. Recency: current docs. Applicability: high for Oracle-compatibility mode scope and syntax deltas.
- [MariaDB CREATE PACKAGE](https://mariadb.com/kb/en/create-package/)
  Authority: official vendor docs. Recency: current docs. Applicability: high for package support and version sensitivity.
- [MariaDB CREATE PACKAGE BODY](https://mariadb.com/docs/server/reference/sql-statements/data-definition/create/create-package-body)
  Authority: official vendor docs. Recency: current docs. Applicability: high for package body, init section, private/public routine mapping.
- [MariaDB DECLARE TYPE](https://mariadb.com/docs/server/reference/sql-statements/programmatic-compound-statements/declare-type)
  Authority: official vendor docs. Recency: current docs. Applicability: high for Oracle-style associative-array compatibility, but version-gated.
- [MariaDB Cursor Overview](https://mariadb.com/docs/server/reference/sql-statements/programmatic-compound-statements/programmatic-compound-statements-cursors/cursor-overview)
  Authority: official vendor docs. Recency: current docs. Applicability: medium-high for cursor semantic differences.
- [MariaDB DECLARE HANDLER](https://mariadb.com/docs/server/reference/sql-statements/programmatic-compound-statements/declare-handler)
  Authority: official vendor docs. Recency: current docs. Applicability: high for exception/handler behavior and precedence.
- [MariaDB Stored Routine Limitations](https://mariadb.com/docs/server/server-usage/stored-routines/stored-routine-limitations)
  Authority: official vendor docs. Recency: current docs. Applicability: high for routine-wide restrictions.
- [MariaDB Stored Function Limitations](https://mariadb.com/kb/en/stored-function-limitations/)
  Authority: official vendor docs. Recency: current docs. Applicability: high for function restrictions, transaction control gaps, no result-set rule.
- [MariaDB CREATE PROCEDURE](https://mariadb.com/docs/server/server-usage/stored-routines/stored-procedures/create-procedure)
  Authority: official vendor docs. Recency: current docs. Applicability: medium-high for transaction statements, sql_mode capture, Oracle subset note.
- [MariaDB EXPLAIN](https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/analyze-and-explain-statements/explain)
  Authority: official vendor docs. Recency: current docs. Applicability: medium-high for estimated vs actual plan validation.

### Validation and rollout practices

- [AWS Prescriptive Guidance: Test the migration](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-database-migration/test-migration.html)
  Authority: official cloud guidance. Recency: current docs. Applicability: high for functional and performance testing gates.
- [AWS Prescriptive Guidance: Testing and validating your applications](https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-replatforming-cots-applications/testing-validating-application.html)
  Authority: official cloud guidance. Recency: current docs. Applicability: high for baseline-before/after comparison and automated acceptance criteria.
- [AWS DMS data validation](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html)
  Authority: official service docs. Recency: current docs. Applicability: high for row/data validation, metrics, and validation-only tasks.
- [AWS DMS data resync](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.DataResync.html)
  Authority: official service docs. Recency: current docs. Applicability: medium-high for mismatch remediation patterns after validation failures.
- [AWS Prescriptive Guidance: Cut over](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-database-migration/cut-over.html)
  Authority: official cloud guidance. Recency: current docs. Applicability: high for CDC sync, flash-cut, active/active, staged traffic movement.
- [AWS Whitepaper: Canary deployments](https://docs.aws.amazon.com/whitepapers/latest/overview-deployment-options/canary-deployments.html)
  Authority: official AWS whitepaper. Recency: current docs. Applicability: medium-high for staged traffic rollout model.
- [AWS Well-Architected: Deploy software programmatically](https://docs.aws.amazon.com/wellarchitected/latest/framework/sec_appsec_deploy_software_programmatically.html)
  Authority: official framework guidance. Recency: current docs. Applicability: medium-high for canary + rollback as mandatory deployment controls.
- [AWS Well-Architected: Test functional requirements](https://docs.aws.amazon.com/wellarchitected/2024-06-27/framework/rel_testing_resiliency_test_functional.html)
  Authority: official framework guidance. Recency: dated framework page, still current. Applicability: medium-high for synthetic/canary validation.
- [AWS SageMaker Shadow Tests](https://docs.aws.amazon.com/zh_tw/sagemaker/latest/dg/shadow-tests-create.html)
  Authority: official service docs. Recency: current docs. Applicability: medium for shadow-traffic pattern definition; used as a general rollout analogy, not a database-specific prescription.
