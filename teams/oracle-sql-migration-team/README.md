---
title: Oracle SQL Migration Team README
team: oracle-sql-migration-team
---

# Oracle SQL Migration Team

This team helps migrate Oracle database objects to one selected target per case: PostgreSQL, Trino, or MariaDB.

Codex-native files are the source of truth. Claude-compatible files are exported under `.claude/`.

## What This Team Handles

First-version scope:

- schema and DDL
- tables, indexes, constraints
- views and materialized views
- sequences and synonyms
- procedures, functions, packages, and triggers
- migration scripts, rollback scripts, and runbooks
- source-behavior tests, semantic diffs, validation reports
- read-only production-adjacent validation evidence

Optional future scope:

- scheduler jobs
- ETL SQL
- batch SQL orchestration

Out of scope:

- application code rewrites
- production writes during validation
- treating Trino as a stored procedure or package target
- automatic promotion of single-case lessons into global rules

## Agents

The team is organised as a small dependency graph. The coordinator does not rewrite SQL; it routes work and enforces gates.

| Agent | What it does | Main outputs | Depends on |
| --- | --- | --- | --- |
| `migration-coordinator` | Orchestrates intake, readiness classification, handoffs, and final go/no-go synthesis | `cases/{case-id}/coordination/` | `oracle-parser-graph-analyst`, one target rewrite specialist, validation, safety, packaging, knowledge |
| `process-reviewer` | Audits handoffs, gate order, retry discipline, and artifact completeness | `cases/{case-id}/process-review/` | All prior phase artifacts |
| `oracle-parser-graph-analyst` | Parses Oracle sources, builds dependency graphs, decomposes complex SQL/packages, profiles Oracle semantics | `cases/{case-id}/analysis/oracle/` | Oracle source inputs |
| `postgresql-rewrite-specialist` | Rewrites Oracle objects to PostgreSQL with explicit semantic gaps | `cases/{case-id}/targets/postgresql/rewrite/` | Oracle analysis, decomposition plan, PostgreSQL version and extension policy |
| `trino-rewrite-specialist` | Rewrites SQL-only Oracle workloads to Trino and rejects procedural targets | `cases/{case-id}/targets/trino/rewrite/` | Oracle analysis, decomposition plan, Trino version and connector constraints |
| `mariadb-rewrite-specialist` | Rewrites Oracle objects to MariaDB with version and `sql_mode` constraints | `cases/{case-id}/targets/mariadb/rewrite/` | Oracle analysis, decomposition plan, MariaDB version and `sql_mode` |
| `semantic-validation-engineer` | Creates source-behavior tests, Oracle baselines, target adaptations, and semantic diff reports | `cases/{case-id}/validation/semantic/` | Oracle analysis, selected target rewrite |
| `performance-regression-reviewer` | Reviews baseline, target plan/statistics, and tuning options after functional readiness | `cases/{case-id}/validation/performance/` | Oracle baseline, target execution evidence |
| `production-safety-engineer` | Assembles read-only production validation evidence, runbook, rollback, and approval dossier | `cases/{case-id}/release/` | Semantic validation, performance review, approval evidence |
| `runtime-package-integrator` | Packages canonical artifacts and dual-format mapping sidecars | `cases/{case-id}/package/`, `cases/{case-id}/mappings/` | All phase outputs |
| `migration-knowledge-curator` | Curates lessons learned, failure patterns, validation cases, and promotion candidates | `cases/{case-id}/knowledge/` | Failed attempts, fixes, validation evidence, human decisions |

## Skills

Skills are reusable playbooks that sharpen how agents do their work. They do not replace agents; they constrain or accelerate them.

| Skill | What it is for | Typical users |
| --- | --- | --- |
| `migration-case-intake` | Collect case inputs, classify readiness, and apply open-input defaults | `migration-coordinator` |
| `parser-graph-decomposition` | Parse Oracle sources, build dependency graphs, and split complex SQL or packages into migration units | `oracle-parser-graph-analyst` |
| `target-feasibility-classification` | Label objects and cases by target feasibility before rewrite begins | `oracle-parser-graph-analyst`, `migration-coordinator` |
| `source-behavior-testing` | Generate Oracle-baselined tests and compare target behavior against source behavior | `semantic-validation-engineer` |
| `feedback-checkpoint-resume` | Bound repair loops and resume from the latest affected checkpoint | all agents |
| `migration-execution-safeguards` | Enforce row-count inventory, conversion reuse, source-name preservation, validation-plan review, and destructive SQL approval | coordinator, parser, rewrite, validation, process review |
| `production-readiness-gates` | Check the prerequisites for `functional-ready` and `production-ready` | `migration-coordinator`, `production-safety-engineer` |
| `production-safety-runbook` | Define read-only production validation, rollback, and go/no-go practices | `production-safety-engineer` |
| `migration-lessons-curation` | Record repeatable lessons, failure patterns, and promotion candidates | `migration-knowledge-curator` |
| `dual-format-packaging` | Keep Codex-native canonical output and Claude-compatible export aligned | `runtime-package-integrator` |
| `target-postgresql-rewrite` | Guide PostgreSQL-specific rewrite decisions and semantic gap handling | `postgresql-rewrite-specialist` |
| `target-trino-rewrite` | Guide SQL-only Trino rewrite decisions and procedural rejection paths | `trino-rewrite-specialist` |
| `target-mariadb-rewrite` | Guide MariaDB rewrite decisions, version gating, and Oracle mode constraints | `mariadb-rewrite-specialist` |
| `performance-regression-review` | Evaluate target plans, statistics, and tuning options after functional readiness | `performance-regression-reviewer` |
| `process-review` | Review workflow quality, handoffs, and artifact completeness | `process-reviewer` |

## Dependency Graph

The main handoff path is:

```text
migration-coordinator
  -> data inventory + conversion registry
  -> oracle-parser-graph-analyst
  -> one target rewrite specialist
  -> semantic-validation-engineer
  -> performance-regression-reviewer
  -> production-safety-engineer
  -> runtime-package-integrator
  -> migration-knowledge-curator
```

Supporting dependencies:

```text
oracle-parser-graph-analyst
  -> parser-graph-decomposition
  -> target-feasibility-classification

semantic-validation-engineer
  -> source-behavior-testing
  -> migration-execution-safeguards
  -> feedback-checkpoint-resume

production-safety-engineer
  -> production-safety-runbook
  -> production-readiness-gates

runtime-package-integrator
  -> dual-format-packaging

migration-knowledge-curator
  -> migration-lessons-curation
```

Process oversight is cross-cutting:

```text
process-reviewer
  -> reviews gate order, retry discipline, checkpoint integrity, and artifact completeness
```

## How The Workflow Runs

Each migration is handled as a case under `cases/{case-id}/`. The coordinator owns case state and gate ordering; specialists own the artifacts for their phase. A case should move forward only when the previous phase has produced enough evidence for the next owner to work safely.

1. Intake starts the case. `migration-coordinator` records the source bundle, selected target engine, target version, readiness target, open inputs, production boundary, approval owners, and initial readiness classification in `cases/{case-id}/coordination/`.
2. Data inventory and conversion registry run before rewrite or validation. `migration-coordinator` records source/target row-count access in `coordination/data-inventory.md` and already converted target objects in `coordination/conversion-registry.md`.
3. Source analysis runs before any target rewrite. `oracle-parser-graph-analyst` parses the Oracle source, builds the dependency graph, writes `analysis/oracle/source-name-map.md`, decomposes packages or complex SQL into migration units, profiles Oracle-specific semantics, and labels target feasibility in `cases/{case-id}/analysis/oracle/`.
4. Exactly one target rewrite specialist is dispatched. The selected specialist writes only the chosen target output under `cases/{case-id}/targets/{engine}/rewrite/`, checks the conversion registry before rewriting, preserves known source names, and isolates unapproved destructive SQL in `destructive-statements-needing-approval.sql`. PostgreSQL, MariaDB, and Trino rewrites are mutually exclusive for a case. Trino accepts only SQL-only workloads and rejects procedural/package targets as redesign work.
5. Source-behavior validation starts with a reviewable plan. `semantic-validation-engineer` writes `validation/semantic/validation-plan.md` and `validation-prerequisites.md`; validation SQL runs only after review is recorded or the coordinator marks the case `plan-only`.
6. Source-behavior validation follows the rewrite and plan review. `semantic-validation-engineer` derives tests from original Oracle behavior, records an Oracle baseline from an approved source or clone, adapts tests to the selected target, records row-count reconciliation, and reports semantic differences in `cases/{case-id}/validation/semantic/`.
7. Performance review runs after functional readiness evidence exists. `performance-regression-reviewer` compares baseline and target execution evidence, records regressions or tuning options, and sends residual performance risks to release review.
8. Production safety is a separate gate. `production-safety-engineer` assembles read-only production-adjacent validation evidence, migration runbook, rollback plan, approval checklist, go/no-go dossier, and residual risk report in `cases/{case-id}/release/`.
9. Packaging happens after phase artifacts are available. `runtime-package-integrator` creates rewrite-only, validation-only, deployment, and mapping package indexes while keeping Codex-native files canonical.
10. Lessons are curated throughout and after the case. `migration-knowledge-curator` records failed attempts, successful fixes, version-specific patterns, contraindications, validation evidence, and promotion candidates without turning single-case notes into global rules automatically.
11. Process review can run across the case. `process-reviewer` audits gate order, artifact completeness, row-count inventory, conversion-registry reuse, source-name preservation, validation-plan approval, destructive SQL approval, role ownership, retry discipline, checkpoint integrity, packaging, and lessons curation without judging SQL correctness.

Readiness, feedback, and safety gates are defined in the sections below. Missing evidence downgrades the case instead of being assumed.

## Start With Codex

Use this folder as the project root or copy the package contents into a target project root.

Primary entry files:

- `AGENTS.md`
- `.codex/config.toml`
- `agents/migration-coordinator.toml`

Start with `migration-coordinator`. Example prompt:

```text
Start a migration case.

case_id: billing_pkg_pg_v1
source: Oracle package, DDL, and view files are under ./oracle-src/
target_engine: postgresql
target_version: 16
readiness_target: functional-ready first, then production-ready
production_validation: read-only replica and sampled compare only
scope: DB migration scope

DBA approver: <name or team>
system owner: <name or team>
```

The coordinator should run intake, dispatch `oracle-parser-graph-analyst`, then dispatch exactly one target rewrite specialist.

## Start With Claude

Claude-compatible export files are under:

- `CLAUDE.md`
- `.claude/agents/`
- `.claude/skills/`
- `.claude/rules/`
- `.claude/docs/`

Start with `.claude/agents/migration-coordinator.md`.

Use the same migration case prompt format as Codex. The Claude export is usable as a compatibility package, but Codex-native files remain canonical.

## Required Case Inputs

Minimum inputs:

- `case_id`
- Oracle source location
- target engine: `postgresql`, `trino`, or `mariadb`
- target version
- readiness target: `feasibility-only`, `functional-ready`, or `production-ready`
- migration scope
- approved read-only production-adjacent validation source, if production-ready is requested
- source row-count access or approved reason it is unavailable, if validation execution is requested
- target row-count access or approved reason it is unavailable, if validation execution is requested
- existing target-object inventory or approved reason it is unavailable
- validation-plan reviewer
- destructive SQL approver, if replacement/drop/delete/truncate steps may be needed
- DBA approver, if production-ready is requested
- system owner, if production-ready is requested

Optional but strongly recommended:

- semantic drift thresholds
- allowed extensions or compatibility layers
- rollback owner and rollback time objective
- cutover model
- security/release approver

## Environment Requirements

The team does not require live database access for every case. Access requirements depend on the requested readiness target.

Connection details should be referenced, not embedded. Generated artifacts must not store credentials or full secret-bearing connection strings. Use environment variables, local secret files, or a team-managed config reference outside the committed case artifacts.

`feasibility-only`:

- Oracle source files, DDL, or exported metadata
- Optional sample data or execution traces
- No live DB connection required

`functional-ready`:

- Oracle baseline source: live Oracle DB, approved clone, or equivalent replayable baseline
- Target DB connection for the selected engine
- Valid target version information
- Validation mode such as `staging`, `test-schema`, or `read-only`
- Any target-specific constraints such as extensions, `sql_mode`, or connector limits

`production-ready`:

- Everything required for `functional-ready`
- Read-only production-adjacent validation source such as replica, shadow, or sampled compare path
- DBA approver
- System owner
- Rollback owner
- Rollback time objective
- Cutover model
- Approval status for required gates
- Residual risk threshold or acceptance rule

Recommended case input shape:

```text
case_id: billing_pkg_pg_v1
readiness_target: functional-ready

source:
  type: oracle
  connection_ref: env:ORACLE_SOURCE_DSN
  baseline: oracle-clone-or-live-read-only

target:
  engine: postgresql
  version: 16
  connection_ref: file:~/.config/oracle-sql-migration-team/connections.yml#billing_pkg_pg_v1.target
  constraints:
    extensions: []
    sql_mode: null
    connector_limits: null

validation:
  mode: staging
  compare_source: target-staging
  data_source: masked-sample

production_validation:
  mode: read-only
  source: prod-replica

approvals:
  dba: <name or team>
  system_owner: <name or team>

rollback:
  owner: <name or team>
  time_objective: 30m
  model: blue-green
```

Suggested reference pattern:

- `env:VAR_NAME` for values supplied by the runtime environment
- `file:/path/to/config.yml#path.in.file` for local or team-managed config
- `secret:provider/key` for secret manager lookups when the runtime supports it

The coordinator should resolve these references during intake and pass only the resolved, non-secret metadata needed by downstream agents.

Use the same shape for Trino and MariaDB, but swap target constraints:

- Trino: connector constraints and SQL-only scope
- MariaDB: `sql_mode`, version, package support, and associative-array support
- PostgreSQL: extension policy, `search_path`, transaction behavior, and package redesign assumptions

## Readiness States

`feasibility-only`:

Use when target version, parser coverage, target support, validation access, or human decisions are missing. Output is assessment and preliminary guidance only.

`functional-ready`:

Requires parse/graph/decomposition, source-behavior tests, Oracle baseline, target rewrite, target execution, and semantic diff status.

Validation execution additionally requires reviewed `validation-plan.md`, resolved validation prerequisites, and row-count inventory or an approved plan-only exception.

`production-ready`:

Requires functional-ready plus performance review, read-only production validation evidence, migration/rollback/runbook, DBA approval, system owner approval, and residual-risk report.

## Workflow

1. Intake gate: collect case inputs and open-input defaults.
2. Data inventory and conversion registry gate: record row-count access and already converted target objects.
3. Parse and graph gate: parse Oracle source, build dependency graph, create source-name map, decompose complex SQL/packages, define migration order.
4. Validation planning gate: produce validation plan and prerequisites for review before execution.
5. Source-behavior test gate: generate tests from Oracle behavior and capture Oracle baseline after plan review.
6. Oracle semantics gate: classify package state, transactions, exceptions, dynamic SQL, dependencies, and side effects.
7. Target rewrite gate: run one selected target specialist with registry reuse, source-name preservation, and destructive SQL isolation.
8. Functional-ready gate: prove target objects build/run and semantic differences are passing, blocked, or accepted.
9. Production-ready gate: review performance, read-only validation evidence, approvals, rollback/runbook, and residual risk.
10. Package gate: assemble rewrite-only, validation-only, and deployment package outputs.
11. Lessons learned gate: record failures, fixes, evidence, and applicability.

## Target Rules

PostgreSQL:

- Partial procedural target.
- Oracle package behavior usually needs redesign or emulation.
- Watch `search_path`, transaction control, exception behavior, and package state.

MariaDB:

- Closer procedural target, but version and `sql_mode` matter.
- Oracle mode does not remove semantic review.
- Package support and associative arrays are version-sensitive.

Trino:

- SQL-only/set-based target.
- Not a stored procedure, package, trigger, autonomous transaction, or package-state target.
- Procedural workloads must become `requires-redesign` or `unsafe-for-auto-migration`.

## Feedback And Resume

Each feedback loop allows at most three automatic repair attempts.

Use `needs-human-decision` immediately for semantic ambiguity, business-rule decisions, unreliable baselines, rollback data repair, production validation uncertainty, or approval rejection.

The team preserves checkpoints. Human hints should resume from the latest affected checkpoint and rerun only impacted downstream artifacts.

## Output Layout Per Case

Expected case artifact layout:

```text
cases/{case-id}/
  coordination/
    data-inventory.md
    conversion-registry.md
  analysis/oracle/
    source-name-map.md
  targets/{engine}/rewrite/
    destructive-statements-needing-approval.sql
  validation/semantic/
    validation-plan.md
    validation-prerequisites.md
    row-count-reconciliation.md
  validation/performance/
  release/
  package/
  mappings/
  knowledge/
  process-review/
```

## Important Docs

- `.codex/docs/open-input-register.md`
- `.codex/docs/target-feasibility-matrix.md`
- `.codex/docs/format-mapping.md`
- `.claude/docs/export-notes.md`

## Safety Defaults

- No production writes.
- No unapproved DELETE, DROP, TRUNCATE, destructive ALTER, or irreversible data repair.
- No validation execution before `validation-plan.md` is reviewed.
- No duplicate rewrite of deployed or approved target objects without a recorded replacement decision.
- No invented replacement column names when source names are known.
- No credentials in generated artifacts.
- No production-ready status without target version.
- No production-ready status without source-behavior baseline.
- No production-ready status without DBA and system owner approval.
- No Trino procedural/package migration without redesign decision.
