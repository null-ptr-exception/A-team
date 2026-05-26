---
title: Oracle SQL Migration Team Phase 1 Decisions
phase: discovery
status: in-progress
---

# Decisions

## Preflight

### Knowns

- User wants an A-Team-generated team for Oracle SQL, stored procedure, and package migration to PostgreSQL, Trino, and MariaDB.
- Production validation is in scope and bounded to read-only production-adjacent validation.
- Current phase is Phase 1 Discovery.

### Unknowns

- None blocking Phase 1. Per-case open inputs are tracked in `open-input-register.md`. Target project path is intentionally unspecified, so the package will be self-contained under `teams/oracle-sql-migration-team/`.

### Plan

- Run structured discovery in the user's language.
- Research current migration and validation constraints before final role design.
- Draft candidate role boundaries only after scope and execution mode are confirmed.
- Submit high-impact discovery decisions for audit before planning.

### Risks

- Treating PostgreSQL, Trino, and MariaDB as interchangeable targets despite different procedural and execution models.
- Building a team that implies unsafe credential handling or production writes despite the confirmed read-only boundary.

## Confirmed Decisions

- Worklog path: `.worklog/202605/oracle-sql-migration-team/phase-1-discovery/`.
- Team slug and generated team name: `oracle-sql-migration-team`.
- Requested delivery format: `dual-format`, confirmed by user on 2026-05-26.
- Canonical authored output remains Codex-native per project runtime contract; generated artifacts must include Claude-compatible mapping/output where appropriate.
- Production validation safety model: read-only validation only, confirmed by user on 2026-05-26. Allowed patterns include production replica, shadow query, and sampled compare. Production writes are out of scope unless explicitly re-opened later.
- Deliverable depth: full migration package, confirmed by user on 2026-05-26, but designed as decomposable layers so rewrite/review, executable validation, and deploy/rollback/runbook outputs can be used independently.
- Target-engine execution model: one primary target per migration case, confirmed by user on 2026-05-26. Supported target paths are PostgreSQL, Trino, and MariaDB.
- Execution mode: `multi-agent`, confirmed by user on 2026-05-26.
- Success standard: production-ready go/no-go, confirmed by user on 2026-05-26. A complete migration case requires semantic-equivalence evidence, performance threshold checks, read-only production validation evidence, rollback/runbook completeness, and residual-risk reporting.
- First-version scope: DB migration scope, confirmed by user on 2026-05-26. Include DDL/schema, view, index, constraint, sequence/synonym, procedure/function/package/trigger, migration and rollback scripts, validation artifacts, and runbook. Treat scheduler jobs, ETL SQL, and batch orchestration as optional/TODO extension items.
- Target-version policy: no fixed versions are known yet, confirmed by user on 2026-05-26. Generated team must require target engine/version per case. If version is missing, the workflow may produce feasibility assessment and preliminary rewrite guidance only, not a production-ready migration package.
- Human approval model: DBA and system owner are mandatory hard gates for production-ready go/no-go. Security/release approver is represented as an optional checklist or project-specific gate.
- Team name and output path: `oracle-sql-migration-team`, generated under `teams/oracle-sql-migration-team/` as a self-contained package because no target project path is specified.

## Confirmed Refinements

- Add explicit mandatory artifacts: AST parse report, parser-failure fallback report, dependency graph, test harness, semantic diff report, performance validation report, and read-only production validation dossier.
- Keep these as pluggable capabilities rather than binding the team to one parser implementation unless the user asks for a concrete parser/tooling stack.
- Rename and expand `oracle-semantics-analyst` to `oracle-parser-graph-analyst`, owning AST parsing, dependency graph, complex SQL/package decomposition, migration order, and Oracle semantics profile.
- Add explicit feedback loop contracts with owners, triggers, correction paths, and stop conditions. Default recommendation: after three failed correction attempts, stop automatic retries and output blocker, attempted fixes, residual risk, and required human decision.
- Split readiness into `functional-ready` and `production-ready`. Performance regression review should not block initial functional validation; it becomes a production-ready gate after the migration can run and semantic validation is addressed.
- Add a lessons learned module owned by dedicated `migration-knowledge-curator` because this knowledge affects future rewrite and validation behavior across cases.
- Do not add a separate decomposition role in the first version. Assign SQL/package decomposition planning to `oracle-parser-graph-analyst`: AST parse, dependency graph, decomposition plan, migration order, and unit boundaries. Revisit a dedicated `sql-decomposition-planner` only if decomposition tooling becomes a major maintained subsystem.
- Add `source-behavior-test gate` before read-only production validation. Tests must be generated from original Oracle behavior, baselined on Oracle or approved clone data, adapted to the target, and used to establish functional readiness before production-adjacent validation.
- Add `loop retry policy`: each feedback loop has up to three automatic repair attempts for auto-fixable issues. Non-auto-fixable issues become `needs-human-decision` immediately; after three failed attempts, mark `blocked` with attempts, evidence, residual risk, and required decision owner.
- Add `checkpointed incremental resume`: every case preserves stage artifacts and attempt history. Human hints or decisions trigger targeted resume/recompute of the affected stage and downstream artifacts rather than a full restart.
- User confirmed the full V3 summary after these refinements were presented. Treat AST/parser/test artifacts and checkpointed resume as confirmed mandatory capabilities, implemented with pluggable tooling and safe fallback behavior.

## Confirmed Phase 1 Requirements Summary

- Team: `oracle-sql-migration-team`.
- Output path: `teams/oracle-sql-migration-team/`.
- Delivery format: `dual-format`; Codex-native canonical plus Claude-compatible/mapping artifacts.
- Execution mode: `multi-agent`.
- Target model: one primary target per case; support PostgreSQL, Trino, and MariaDB conversion paths.
- First-version scope: DB migration scope: schema/DDL, table, index, constraint, view/materialized view, sequence/synonym, procedure, function, package, trigger, migration script, rollback script, runbook, validation artifacts, and read-only production validation evidence.
- Optional/TODO extension: scheduler jobs, ETL SQL, and batch SQL orchestration.
- Production validation boundary: read-only only; production writes are out of scope.
- Target-version policy: target engine and version required per production-ready case. Missing version downgrades output to feasibility/preliminary.
- Readiness model: `feasibility-only`, `functional-ready`, and `production-ready`.
- Functional-ready gate: parse/graph/decomposition complete, source-behavior tests and Oracle baseline established, target rewrite builds/runs, semantic diff is passing or explicitly accepted.
- Production-ready gate: performance regression review, read-only production validation evidence, migration/rollback/runbook, DBA and system owner approval, residual-risk report.
- Feedback model: per-loop retry policy, human-decision escalation, checkpointed incremental resume.
- Learning model: lessons learned module with observed/validated/promoted/deprecated knowledge states.
- Role set: `migration-coordinator`, `process-reviewer`, `oracle-parser-graph-analyst`, `postgresql-rewrite-specialist`, `trino-rewrite-specialist`, `mariadb-rewrite-specialist`, `semantic-validation-engineer`, `performance-regression-reviewer`, `production-safety-engineer`, `runtime-package-integrator`, `migration-knowledge-curator`.

## Audit Remediation

### Condition 1: AST/Test/Checkpoint Confirmation

- Resolution: user confirmed the V3 full-content summary after AST parser, dependency graph, source-behavior tests, feedback loops, and checkpointed incremental resume were included.
- Planning instruction: keep these capabilities mandatory, but implement parser and validation tooling as pluggable adapters with safe fallback. Parser failure or missing test baseline prevents `production-ready`.

### Condition 2: Open-Input Register

- Resolution: added `open-input-register.md`.
- Planning instruction: carry these inputs into generated case templates and coordinator intake rules:
  - semantic drift thresholds
  - production validation access envelope
  - rollback/cutover model and SLO
  - target version/extensions/compatibility policy

### Condition 3: Trino Feasibility Matrix

- Resolution: added `target-feasibility-matrix.md`.
- Planning instruction: Trino must be documented as `sql-only-to-trino` for set-based/query workloads. Oracle packages, stored procedures, triggers, autonomous transaction patterns, and session package state must route to `requires-redesign` or `unsafe-for-auto-migration`.

### Condition 4: Lessons Learned Ownership

- Resolution: keep dedicated `migration-knowledge-curator`.
- Rationale: cross-case lessons can change future rewrite and validation behavior, so they need a separate curator and promotion workflow rather than incidental packaging notes.
- Handoffs:
  - Receives parse/rewrite/validation/performance/production loop attempt histories.
  - Receives human hints, `accepted-risk`, and `blocked` decisions from `migration-coordinator`.
  - Receives final package summaries from `runtime-package-integrator`.
  - Produces `lessons-learned.md`, `rewrite-pattern-catalog.yaml`, `known-failure-patterns.yaml`, `validation-case-library/`, and `promotion-candidates.md`.
  - `process-reviewer` audits whether lesson records are complete; it does not promote lessons.

## Pre-Dispatch Notes

### Decision Auditor

- Must audit Phase 1 discovery decisions before Phase 2 planning.
- Correct owner because discovery decisions include high-impact safety, target-engine, role-boundary, production validation, and dual-format decisions.
- Ready context: `references.md`, `findings.md`, `decisions.md` in this worklog folder.
- Return checks: verdict must identify BLOCK/PASS_WITH_CONDITIONS/PASS, classify decision risks, and write or propose `audit.md`.

### Role Designer

- Must propose the smallest useful multi-agent role map for the confirmed migration team requirements.
- Correct owner because Phase 1 now needs role coverage and boundary validation before requirements summary confirmation.
- Ready context: this worklog folder, domain research findings, confirmed decisions, and role granularity rules.
- Return checks: include coordinator and process reviewer; show why target-specific rewrite is split or grouped; identify parallelism and file ownership; avoid final generation.

## Pre-Dispatch Notes

### Requirements Analyst

- Must identify missing discovery inputs and produce a concise requirements-summary draft from the current user brief.
- Correct owner because Phase 1 requires explicit confirmation of objectives, scope, workflow, role coverage, output format, and execution mode.
- Ready context: this worklog folder and the user statement recorded in `references.md`.
- Return checks: no premature final role design; missing items must be expressed as confirmable questions.

### Domain Researcher

- Must investigate migration and validation constraints that materially affect team role design.
- Correct owner because Oracle PL/SQL packages, target SQL engines, and production validation practices are domain-specific and should not be guessed.
- Ready context: this worklog folder, candidate workflow stages, and target engines.
- Return checks: distinguish facts from recommendations; call out where PostgreSQL, Trino, and MariaDB require different roles or gates.

## 2026-05-26 Domain Research Recommendations

### Adopt

- Add an explicit `engine-feasibility gate` before any rewrite phase.
  Rationale: Trino procedural capability is fundamentally narrower than PostgreSQL and MariaDB, while MariaDB compatibility is version/mode sensitive.
  Evidence: Trino CALL, SQL UDF, SQL statement support; MariaDB CREATE PACKAGE, DECLARE TYPE, SQL_MODE=ORACLE; PostgreSQL transaction and schema docs.
  Downstream impact: role design should not assume one rewriter can safely cover all targets.

- Add an `Oracle semantics extraction gate` before target-specific transformation.
  Rationale: package state, initialization, overloads, autonomous transactions, dynamic SQL, and exception behavior materially affect migration safety.
  Evidence: Oracle package/state/init/autonomous docs; PostgreSQL and MariaDB procedural docs.
  Downstream impact: likely requires a dedicated analyzer/reviewer capability before code generation.

- Add a `semantic equivalence gate` that validates results, side effects, and error behavior separately.
  Rationale: data equality alone does not prove routine equivalence when transaction boundaries or handler behavior differ.
  Evidence: PostgreSQL exception/subtransaction behavior; MariaDB handler precedence and function restrictions; Oracle autonomous transaction semantics.
  Downstream impact: team workflow must generate comparison artifacts, not only rewritten SQL.

- Add a `production-safe rollout ladder`: lab baseline -> production-like replay -> source/target sync proof -> shadow-query or read-only mirrored checks -> canary traffic shift -> final cutover -> rollback evidence.
  Rationale: official migration guidance requires baseline comparison, sync verification, and staged traffic movement; canary guidance requires rollback controls.
  Evidence: AWS testing/validation guidance; AWS DMS validation; AWS cutover; AWS canary and shadow references.
  Downstream impact: team needs validation and release-safety responsibilities even if it never writes application code.

- Add a `performance-regression gate` per engine, not one shared performance checklist.
  Rationale: Oracle, PostgreSQL, Trino, and MariaDB expose different plan/statistics surfaces and optimizer behavior.
  Evidence: Oracle DBMS_XPLAN; PostgreSQL pg_stat_statements; Trino EXPLAIN ANALYZE and statistics; MariaDB EXPLAIN/ANALYZE.
  Downstream impact: role design should expect engine-specific benchmark interpretation.

### Avoid

- Avoid treating Trino as a drop-in target for Oracle packages or stored procedures.
  Evidence: Trino CALL only invokes connector-defined procedures; SQL UDFs cannot run queries.

- Avoid assuming PostgreSQL can preserve Oracle package semantics without redesign.
  Evidence: PostgreSQL docs expose procedures/functions/schemas, but not Oracle-style packages; transaction and savepoint behavior differ.

- Avoid relying on MariaDB Oracle mode without pinning exact server version and required feature set.
  Evidence: package support and Oracle-style associative arrays are version-gated; routine behavior is also captured by `sql_mode` at creation time.

- Avoid green-lighting any migration solely from syntax conversion success.
  Evidence: AWS migration guidance requires functional and performance validation with baseline comparison.

### No established reference / needs user context

- No established reference found for acceptable semantic drift thresholds.
  Needed from user: which differences are acceptable in exception text, null ordering, implicit casting, date arithmetic, sequence behavior, and transaction timing.

- No established reference found for production validation safety envelope.
  Needed from user: whether the generated team may access production directly, only replicas/read-only mirrors, or no live systems at all.

- No established reference found for rollback SLO and cutover model.
  Needed from user: flash cut, active/active, dual-write, CDC-only, or read-only verification before switch.

- No established reference found for target-version policy.
  Needed from user: PostgreSQL major version, MariaDB major version, Trino version, and whether extensions or compatibility layers are allowed.

## 2026-05-26 Phase 1 Role Coverage Proposal

### Recommended minimum useful role set

- Keep one non-executing coordinator and one dedicated process reviewer.
  Rationale: required by runtime rules; process review must stay separate from deliverable QA.

- Keep Oracle semantics extraction as its own role.
  Rationale: package state, initialization blocks, overloads, autonomous transactions, dynamic SQL, exception behavior, and DB object dependency discovery form one reusable upstream expertise center for every target path.

- Split target rewrite into three target-specific roles: PostgreSQL rewrite, Trino rewrite, and MariaDB rewrite.
  Rationale: PostgreSQL is a partial procedural target, Trino is a SQL/query-engine target rather than a package/procedure target, and MariaDB compatibility is highly version and `sql_mode` sensitive. Merging these targets into one generic rewriter would hide hard feasibility boundaries.

- Keep semantic validation separate from performance review.
  Rationale: semantic equivalence checks result sets, side effects, and error behavior, while performance review owns baseline capture, plan interpretation, and regression thresholds. The pass/fail criteria are different enough to justify separate owners.

- Keep production safety and rollout evidence separate from rewrite and validation.
  Rationale: migration sequencing, rollback, runbook completeness, read-only production validation evidence, and human approval gates form a distinct go/no-go responsibility that should not be diluted into code rewrite work.

- Keep dual-format/runtime packaging separate from migration-domain roles.
  Rationale: Codex-native canonical output, Claude-compatible mapping artifacts, and self-contained package assembly are format/runtime concerns, not migration correctness concerns.

- Keep `migration-knowledge-curator` as a dedicated cross-case learning role.
  Rationale: lessons learned can affect future parser, rewrite, validation, and production-readiness behavior. Promotion from observed case note to reusable pattern needs distinct ownership, evidence states, and deprecation handling.

### Roles intentionally not split in Phase 1

- Do not split Oracle analysis into separate inventory, dependency, and package-semantics roles yet.
  Rationale: the handoffs would be constant and the expertise center is still one Oracle-source analysis function.

- Do not split validation into engine-specific validator roles yet.
  Rationale: one validation owner can run per-engine fixtures/checklists while preserving one comparison contract for all targets.

- Do not split production safety into separate deploy engineer and approval manager roles yet.
  Rationale: current scope is read-only production validation plus release package completeness, not live production change execution.

### Proposed topology direction

- Use a hybrid topology: `coordinator -> Oracle parser/graph/semantics -> source-behavior tests -> selected target rewrite -> semantic validation -> functional-ready -> performance review -> production safety -> dual-format/runtime packager -> coordinator synthesis`, with the process reviewer auditing handoffs and gate discipline throughout.
- `migration-knowledge-curator` observes every loop outcome after each stage and updates cross-case lessons after final coordinator synthesis.
