---
title: Oracle SQL Migration Team Phase 1 Findings
phase: discovery
---

# Findings

## Current Knowns

- The requested team should support Oracle SQL, stored procedures, and packages.
- Target dialects include PostgreSQL, Trino, and MariaDB.
- The workflow must include read-only validation against production-adjacent data or traffic: production replica, shadow query, or sampled compare. Production writes are out of scope.
- Requested output format is `dual-format`; Codex-native remains canonical and Claude-compatible/mapping artifacts must be generated.
- Deliverable depth should target a full migration package, including rewrite artifacts, validation scripts/diffs/baselines, migration scripts, rollback scripts, and runbook.
- Deliverables must be modular and independently usable, so the team should support partial runs for rewrite-only, validation-only, and deployment-package-only workflows.
- Each migration case should select one primary target engine. The team still needs three supported conversion paths: PostgreSQL, Trino, and MariaDB.
- Execution mode is `multi-agent`; role boundaries should support coordinator-led specialist work and safe parallelism.
- Migration-case success standard is production-ready go/no-go: semantic equivalence, acceptable performance regression, read-only production validation evidence, rollback/runbook completeness, and explicit residual risk.
- First-version scope is DB migration scope: schema/DDL, views, indexes, constraints, sequences/synonyms, stored procedures, functions, packages, triggers, migration/rollback scripts, validation artifacts, and runbook. Scheduler jobs, ETL SQL, and batch orchestration are optional backlog items for later extension.
- No fixed target versions are currently known. Because PostgreSQL, MariaDB, and Trino capabilities are version-sensitive, each migration case must provide target engine and version before production-ready output can be claimed.
- Human approval model should use DBA and system owner as mandatory hard gates, with security/release approval represented as an optional checklist/gate depending on project governance.
- Team name/output path is `oracle-sql-migration-team`, generated under `teams/oracle-sql-migration-team/` as a self-contained package.
- Explicit AST parsing, dependency graph, test harness, and validation needs should become mandatory workflow artifacts rather than informal implementation details. This may either strengthen `oracle-semantics-analyst` ownership or justify a separate parsing/graph tooling role if the generated team is expected to build or maintain parser adapters.
- Feedback loops should be explicit contracts: parse, rewrite, semantic validation, performance, production-readiness, and process review loops need triggers, owners, and stop conditions.
- Performance should be staged after functional readiness. Functional readiness proves parse/graph/rewrite/semantic validation and runnable validation package; production readiness adds performance regression review, read-only production validation evidence, approval, and rollout safety.
- The team should include a lessons learned mechanism that records case-specific failed attempts, successful rewrites, validation evidence, target engine/version constraints, and promotion status. This should be curated rather than automatically promoted into rules, because migration lessons can be unsafe if applied outside their version/semantic context.
- Complex SQL and package decomposition should be part of the parser/graph analysis stage for the first version. It needs AST parsing, dependency graphing, decomposition plan, and migration ordering before target rewrite. A dedicated decomposition role is only justified if automated decomposition tooling becomes large enough to require separate ownership.
- Source-behavior test generation must precede read-only production validation. The workflow should derive tests from original Oracle SQL/routines, execute or baseline them against Oracle or an approved non-production clone, adapt them for the target, and require functional validation before production-adjacent comparison.
- Feedback loops apply per loop/stage, not globally per case. Auto-fixable failures can receive up to three AI repair attempts per loop. Semantic ambiguity, business-rule decisions, unreliable baselines/samples, non-equivalent Oracle behavior, and approval/risk decisions should immediately become `needs-human-decision`.
- Human intervention should not force a full restart. Each case needs checkpointed artifacts and attempt history so the coordinator can resume the same stage, roll back to the affected checkpoint, rerun impacted downstream artifacts only, continue with accepted risk, or mark the case blocked.
- User explicitly confirmed the V3 summary after AST/dependency/test artifacts and checkpointed incremental resume were included, so these are confirmed requirements rather than provisional planning assumptions.
- Audit remediation adds an open-input register for unresolved per-case inputs: semantic drift thresholds, production validation access envelope, rollback/cutover model, and target version/extensions policy. Each input has a safe default.
- Audit remediation adds an object-type-by-target feasibility matrix. Trino is explicitly limited to SQL-only/set-based workloads or redesign-required cases; it is not a stored procedure/package migration target.
- The lessons learned capability remains a dedicated role, `migration-knowledge-curator`, because cross-case pattern promotion affects future rewrite and validation behavior. It receives attempt histories, accepted-risk decisions, validation evidence, and final package summaries from upstream roles.

## Current Unknowns

- Per-case semantic drift thresholds.
- Per-case approved read-only production-adjacent validation source.
- Per-case rollback/cutover model and SLO.
- Per-case target version, extension policy, compatibility layers, and connector constraints.
- Target project path remains unspecified by design; generate a self-contained package with copy/adaptation notes.

## Candidate Workflow Stages

- Inventory and dependency discovery.
- Oracle dialect and PL/SQL/package analysis.
- Target engine selection and feasibility classification.
- SQL/procedure rewrite planning.
- Dialect-specific rewrite implementation.
- Semantic equivalence testing.
- Performance and query-plan review.
- Production-safe validation and rollout evidence.
- Final migration report and residual-risk handoff.

## 2026-05-26 Domain Research Sidecar Findings

### Sourced facts

- Oracle packages are not just namespace containers. Package specifications expose public types, variables, constants, exceptions, cursors, and subprograms; package bodies contain implementation and can also hold private declarations. Each session gets its own package instantiation, and stateful package state persists for the life of a session unless special cases apply.
  Refs: Oracle PL/SQL Packages; Package Instantiation and Initialization; Package State.
- Oracle package code may depend on session-persistent mutable state, initialization sections, overloaded subprograms, and `AUTONOMOUS_TRANSACTION`. Autonomous transactions are independent of the main transaction and can commit or roll back without affecting the caller.
  Refs: Package State; Overloaded Subprograms; AUTONOMOUS_TRANSACTION Pragma; Autonomous Transactions.
- PostgreSQL PL/pgSQL supports procedures and transaction control, but only in `CALL` or `DO` contexts that are top-level or nested without intervening commands. If `CALL` runs inside a transaction block, the procedure cannot issue transaction control. PL/pgSQL does not support savepoint commands directly; exception blocks act as subtransactions, and transaction end is not allowed inside such blocks.
  Refs: PostgreSQL CALL; PL/pgSQL Transaction Management.
- PostgreSQL docs expose schemas, functions, and procedures rather than an Oracle-style package object. PostgreSQL `search_path` is semantically important and can also create security and name-resolution risk if unqualified names are reused.
  Refs: PostgreSQL Schemas.
- PostgreSQL dynamic SQL through `EXECUTE` is reparsed/replanned each time, unlike normal cached statement execution paths.
  Refs: PostgreSQL PL/pgSQL Basic Statements.
- Trino `CALL` is for connector-defined procedures, and stored procedures in connected systems are not directly callable through Trino `CALL`. Trino SQL UDFs are scalar routines only; they cannot execute queries, recursion, or mutual recursion. Trino transaction support varies by connector, and most connectors do not support transactions.
  Refs: Trino CALL; Trino SQL user-defined functions; Trino SQL statement support.
- MariaDB now has first-class package syntax, but version and mode matter: `CREATE PACKAGE` can be used in Oracle SQL mode, or in any mode from MariaDB 11.4; `CREATE PACKAGE BODY` supports Oracle mode and non-Oracle mode variants. MariaDB Oracle mode changes routine syntax, but MariaDB still documents behavior differences and routine limitations.
  Refs: MariaDB CREATE PACKAGE; CREATE PACKAGE BODY; SQL_MODE=ORACLE.
- MariaDB Oracle-style associative arrays are version-gated. `DECLARE TYPE` support for Oracle-style `INDEX BY` tables starts at MariaDB 12.1, and MariaDB documents differences from Oracle such as constructor key restrictions and no nested associative arrays.
  Refs: MariaDB DECLARE TYPE.
- MariaDB cursors are non-scrollable, read-only, and assensitive. MariaDB handlers use precedence rules by error code, then SQLSTATE, then error class; `UNDO` handlers are not supported. Stored functions cannot return result sets or execute explicit/implicit commit or rollback statements. Stored procedures can contain transaction statements such as `COMMIT`. MariaDB stores the `sql_mode` in force at routine creation and executes later using that stored mode.
  Refs: MariaDB Cursor Overview; DECLARE HANDLER; Stored Routine Limitations; Stored Function Limitations; CREATE PROCEDURE.
- AWS migration guidance treats functional testing, performance testing, baseline capture, and acceptance-criteria comparison between current and target environments as mandatory migration work. AWS DMS exposes data-validation metrics and validation-only workflows, and cutover guidance explicitly requires schema conversion completion, source-target sync verification, and optionally gradual traffic movement in active/active configurations.
  Refs: Test the migration; Testing and validating your applications; AWS DMS data validation; Cut over.
- AWS canary and shadow guidance establishes three reusable rollout ideas: shift only a small percentage of production traffic first, require explicit rollback mechanisms during canary, and duplicate production requests to a shadow path while capturing requests/responses for comparison.
  Refs: Canary deployments; Deploy software programmatically; AWS SageMaker Shadow Tests.

### Inference

- Oracle package-heavy workloads cannot be treated as simple SQL dialect rewrites. A large share of the complexity lives in package state, initialization order, overloaded entry points, exception behavior, and autonomous transaction semantics.
- PostgreSQL should be treated as a partial procedural target, not a one-to-one PL/SQL target. Session-global package state and autonomous transaction patterns require redesign, emulation, or explicit de-scoping.
- Trino is not a general stored-procedure destination for Oracle packages. It is a query engine target for set-based SQL and limited scalar UDF logic. Procedural workloads must be rejected, split, or offloaded to another execution layer.
- MariaDB is materially closer than Trino for Oracle routine migration, but compatibility is highly version-sensitive. A team that does not pin MariaDB version and `sql_mode` early will produce unstable or misleading migrations.
- Semantic-equivalence testing for migrated routines must cover three dimensions, not one: result sets and output parameters, side effects and transaction boundaries, and error/exception behavior.
- Production validation cannot rely only on offline test fixtures for this domain. Because optimizer behavior, lock behavior, statistics, and connector support change runtime semantics, production-like and production-adjacent checks are required before cutover.

### Recommendations

- Add a mandatory feasibility-classification stage before rewrite. Every Oracle object should be labeled at least as `portable-to-postgresql`, `portable-to-mariadb`, `sql-only-to-trino`, `requires-redesign`, or `unsafe-for-auto-migration`.
- Force separate migration paths for PostgreSQL, Trino, and MariaDB. A single generic "target-SQL rewriter" role would hide hard semantic differences and cause unsafe output.
- Require a package-semantics analyzer that detects: package state, initialization blocks, overloaded routines, autonomous transactions, dynamic SQL, cursor usage, exception handlers, DBMS package dependencies, and DDL/TCL in routines.
- Require a validation harness that can compare Oracle and target outputs on golden datasets, capture row-level diffs where possible, and record exception-code/message differences where exact equivalence is impossible.
- Require performance baselining on source before migration. PostgreSQL `pg_stat_statements`, Trino `EXPLAIN ANALYZE` and table statistics, MariaDB `EXPLAIN`/`ANALYZE`, and Oracle `DBMS_XPLAN` are enough to justify engine-specific performance roles or substeps.
- Require rollout evidence, not only generated SQL. At minimum: pre-cutover sync proof, semantic test pass report, shadow-query or equivalent read-only comparison, canary gate, and documented rollback path.

### Failure modes and boundary conditions

- Oracle routines that rely on autonomous transactions for audit logging or out-of-band commits are especially risky for PostgreSQL and Trino targets.
- Oracle code using mutable package globals across calls is a red flag for PostgreSQL and Trino. MariaDB may be closer, but only if the deployed version and Oracle-mode feature set support the used constructs.
- Trino may still be a valid target for rewritten analytical SQL, views, or transformed set-based functions, but not for package bodies that require query-executing procedural logic.
- MariaDB Oracle mode reduces syntax churn but does not eliminate semantic review. Routine limitations, function restrictions, and version-gated features still force human review.
- PostgreSQL namespace mapping through schemas can introduce `search_path` ambiguity and privilege risk if the migration assumes Oracle package-name resolution without qualification.

## Requirements Analyst Sidecar Findings

- Discovery is incomplete until the user confirms objective success criteria, production validation boundary, deliverable depth, target-engine coverage model, requested format, execution mode, and required human-in-the-loop approvals.
- The requested team likely needs these core deliverables: Oracle source inventory and migration classification, target rewrite artifacts or rewrite specs, validation evidence package, production validation/risk report, and explicit exception list for unsupported or architecture-rewrite cases.
- Candidate workflow can be framed as Inventory -> Analysis -> Rewrite -> Validation -> Production Gate -> Handoff.
- Production validation must not be interpreted as permission for production writes unless the user explicitly confirms that safety model.
- Working assumption leans multi-agent because target engines and validation concerns can be split by specialty, but single-agent remains possible if the user wants review-only work or one target engine per run.
- Role names remain provisional only; final role design must wait for confirmed requirements.
