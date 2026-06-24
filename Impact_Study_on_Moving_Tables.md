# Impact Study on Moving Tables

**Date:** 2026-06-23  
**Scope:** Tables proposed for removal from the `configuration` database  
**Services:** admin-service, rule-studio (backend + database), connection-studio (backend), frms-coe-lib

---

## Table of Contents

1. [Overview](#overview)
2. [Group 1: Move to Dev Tools DB](#group-1-move-to-dev-tools-db)
   - [trs\_nodes](#table-trs_nodes)
   - [trs\_rule\_flow](#table-trs_rule_flow)
   - [trs\_rules](#table-trs_rules)
   - [simulation\_logs](#table-simulation_logs)
   - [Shared Changes for All Dev Tools DB Moves](#shared-changes-for-all-dev-tools-db-moves)
3. [Group 2: Move to Enrichment DB](#group-2-move-to-enrichment-db)
   - [job\_history](#table-job_history)
4. [Impact Summary Matrix](#impact-summary-matrix)
5. [Consolidated File Change List](#consolidated-file-change-list)

---

## Overview

This document details the exact impact of every proposed table movement. For each table, it identifies:
- Which HTTP endpoints are affected
- Every file that must be changed across the stack
- What specifically must change in each file

The movements are grouped into two operations:
1. **Move to Dev Tools DB** — `trs_nodes`, `trs_rule_flow`, `trs_rules`, `simulation_logs`
2. **Move to Enrichment DB** — `job_history`

```mermaid
graph LR
    subgraph tables["Tables Leaving configuration DB"]
        direction TB
        t8[trs_nodes]
        t9[trs_rule_flow]
        t10[trs_rules]
        t11[simulation_logs]
        t12[job_history]
    end

    subgraph dest["Destination"]
        direction TB
        dev[("Dev Tools DB\n— new database")]
        enr[("Enrichment DB\n— existing")]
    end

    t8 & t9 & t10 & t11 --> dev
    t12 --> enr

    classDef devt    fill:#dbeafe,stroke:#3b6fd4,color:#1e3a6e,rx:6
    classDef enrichm fill:#fff3cd,stroke:#b08000,color:#5a3e00,rx:6
    classDef src     fill:#f3f5f8,stroke:#8a95a3,color:#2d3748,rx:4

    class dev devt
    class enr enrichm
    class t8,t9,t10,t11,t12 src
```

[↑ Table of Contents](#table-of-contents)

---

## Group 1: Move to Dev Tools DB

These four tables (`trs_nodes`, `trs_rule_flow`, `trs_rules`, `simulation_logs`) are used exclusively by Rule Studio for development-time authoring. None are consumed by the Tazama runtime processing pipeline.

---

### Table: `trs_nodes`

**Affected endpoints:**

| Service | Method | Path |
|---------|--------|------|
| admin-service | GET | `/v1/admin/nodes` |
| admin-service | POST | `/v1/admin/nodes/create` |
| admin-service | DELETE | `/v1/admin/nodes/:nodeId` |
| admin-service | POST | `/v1/admin/nodes/query` |
| rule-studio backend | GET | `/nodes` |
| rule-studio backend | POST | `/nodes/create` |
| rule-studio backend | DELETE | `/nodes/:nodeId` |
| rule-studio backend | POST | `/nodes/execute-query` |

**Files to change and what to change:**

**1. `admin-service/src/index.ts`**  
- Add `Database.DEV_TOOLS` to the `CreateStorageManager` call alongside the existing databases.
- Alternatively, if Dev Tools DB reuses the existing `SIMULATION` handle: map nodes to `databaseManager._simulation` (but a dedicated enum value is preferred for clarity).

**2. `admin-service/src/services/database.logic.service.ts`**  
- In `handlePostExecuteSqlStatement()`, add a case for `'dev_tools'` (or whatever the new enum value is) → `databaseManager._devTools`.
- The `handlePostExecuteSqlStatement('configuration', ...)` call in `node.repository.ts` must be updated to use `'dev_tools'`.

**3. `admin-service/src/repositories/configuration/node.repository.ts`**  
- Change every `handlePostExecuteSqlStatement('configuration', ...)` call to `handlePostExecuteSqlStatement('dev_tools', ...)`.
- No SQL query changes needed — table schema stays identical.

**4. `frms-coe-lib/src/services/dbManager.ts` (or `config/database.config.ts`)**  
- Add `DEV_TOOLS = 'devTools'` to the `Database` enum.
- Extend `ManagerConfig` and `DatabaseManagerType` to include `devToolsConfig?: DBConfig` and `_devTools?: Pool`.

**5. `frms-coe-lib/src/builders/devToolsBuilder.ts` (new file)**  
- Create a builder that establishes a PostgreSQL pool for the Dev Tools DB. Can be modelled directly on `configurationBuilder.ts`.

**6. `rule-studio/database/init/01-create-tables.sql`**  
- Remove the `CREATE TABLE trs_nodes` definition from this file (lines 52–61 and 115–124 — the duplicate).
- This DDL should live in the Dev Tools DB migration scripts.

**7. Dev Tools DB migration scripts (new, outside current repos)**  
- Add `CREATE TABLE trs_nodes (...)` with the same schema.
- Add appropriate indexes: `idx_nodes_tenant_id`.

[↑ Table of Contents](#table-of-contents)

---

### Table: `trs_rule_flow`

**Affected endpoints:**

| Service | Method | Path |
|---------|--------|------|
| admin-service | POST | `/v1/admin/trs/rule-flow/:id` |
| admin-service | GET | `/v1/admin/trs/rule-flow/:ruleId` |
| admin-service | GET | `/v1/admin/trs/rule-flow/status/:ruleId` |
| admin-service | PUT | `/v1/admin/trs/rule-flow/:id` |
| rule-studio backend | POST | `/rules/api/:ruleId/flow` |
| rule-studio backend | GET | `/rules/api/:ruleId/flow` |
| rule-studio backend | GET | `/rules/api/:ruleId/flow/status` |
| rule-studio backend | PUT | `/rules/api/:ruleId/flow` |

**Files to change and what to change:**

**1. `admin-service/src/index.ts`**  
- Same as `trs_nodes`: add `Database.DEV_TOOLS` initialisation.

**2. `admin-service/src/services/database.logic.service.ts`**  
- Add `'dev_tools'` case as described above for `trs_nodes`.

**3. `admin-service/src/repositories/configuration/rule-flow.repository.ts`**  
- Change every `handlePostExecuteSqlStatement('configuration', ...)` call to `handlePostExecuteSqlStatement('dev_tools', ...)`.
- No SQL query changes needed.

**4. `admin-service/src/services/rule-flow.logic.service.ts`**  
- No direct database calls in this file, but verify that it does not pass `'configuration'` as a database name to any helper. If it does, update to `'dev_tools'`.

**5. `frms-coe-lib` changes**  
- Same changes as described for `trs_nodes` (enum, builder, ManagerConfig).

**6. `rule-studio/database/init/01-create-tables.sql`**  
- Remove `CREATE TABLE trs_rule_flow` (lines 3–16 and 66–79).
- This DDL moves to Dev Tools DB migrations.

**7. Dev Tools DB migration scripts**  
- Add `CREATE TABLE trs_rule_flow (...)` with identical schema.
- Add index: `idx_trs_rule_flow_rule_id`.

[↑ Table of Contents](#table-of-contents)

---

### Table: `trs_rules`

**Affected endpoints:**

| Service | Method | Path |
|---------|--------|------|
| admin-service | POST | `/v1/admin/trs/rule` |
| admin-service | POST | `/v1/admin/trs/rules/:offset/:limit` |
| admin-service | GET | `/v1/admin/trs/rules/:id` |
| admin-service | PUT | `/v1/admin/trs/rule/:ruleId` |
| admin-service | POST | `/v1/admin/trs/rule/clone/:ruleId` |
| admin-service | PUT | `/v1/admin/trs/rule/updateStatus/:ruleId` |
| admin-service | GET | `/v1/admin/trs/rule-ids` |
| admin-service | GET | `/v1/admin/trs/rule-configuration/:ruleId` |
| rule-studio backend | POST | `/rules/api/create` |
| rule-studio backend | POST | `/rules/api/all` |
| rule-studio backend | GET | `/rules/api/:id` |
| rule-studio backend | PUT | `/rules/api/:ruleId` |
| rule-studio backend | POST | `/rules/api/clone/:ruleId` |
| rule-studio backend | PUT | `/rules/api/:ruleId/status` |
| rule-studio backend | GET | `/rules/api/ids` |

**Files to change and what to change:**

**1. `admin-service/src/index.ts`**  
- Add `Database.DEV_TOOLS` to `CreateStorageManager`.

**2. `admin-service/src/services/database.logic.service.ts`**  
- Add `'dev_tools'` case.

**3. `admin-service/src/repositories/configuration/rule.repository.ts`**  
- Change every `handlePostExecuteSqlStatement('configuration', ...)` to `handlePostExecuteSqlStatement('dev_tools', ...)`.
- This file has all CRUD + clone + status update queries for `trs_rules`.

**4. `admin-service/src/services/rule.logic.service.ts`**  
- Review for any direct `'configuration'` database name references and update to `'dev_tools'`.

**5. `admin-service/src/repositories/configuration/rule-flow.repository.ts`**  
- `trs_rule_flow` has a FK to `trs_rules`. After move, both tables are in Dev Tools DB so the FK remains valid. No query changes needed beyond the database handle change.

**6. `admin-service/src/repositories/configuration/simulation-logs.repository.ts`**  
- `simulation_logs` also has a FK to `trs_rules`. After move, both tables must be in Dev Tools DB (consistent with recommendation). Same database handle change needed.

**7. `frms-coe-lib` changes**  
- Same enum/builder/ManagerConfig changes as `trs_nodes`.

**8. `rule-studio/database/init/01-create-tables.sql`**  
- Remove `CREATE TABLE trs_rules` (lines 19–38 and 82–101 — both copies).
- Move DDL to Dev Tools DB migrations.

**9. Dev Tools DB migration scripts**  
- Add `CREATE TABLE trs_rules (...)` with full schema including all indexes: `idx_trs_rules_tenant_id`, `idx_trs_rules_status`, `idx_trs_rules_version`, `idx_trs_rules_tenant_status`.

[↑ Table of Contents](#table-of-contents)

---

### Table: `simulation_logs`

**Affected endpoints:**

| Service | Method | Path |
|---------|--------|------|
| admin-service | POST | `/v1/admin/simulation-logs/insert` |
| admin-service | GET | `/v1/admin/simulation-logs/:ruleId` |
| rule-studio backend | POST | `/simulation-logs/insert/:ruleId` |
| rule-studio backend | GET | `/simulation-logs/:ruleId` |

**Files to change and what to change:**

**1. `admin-service/src/index.ts`**  
- `Database.DEV_TOOLS` initialisation (same as above).

**2. `admin-service/src/services/database.logic.service.ts`**  
- Add `'dev_tools'` case.

**3. `admin-service/src/repositories/configuration/simulation-logs.repository.ts`**  
- Change every `handlePostExecuteSqlStatement('configuration', ...)` to `handlePostExecuteSqlStatement('dev_tools', ...)`.
- `simulation_logs` has a FK to `trs_rules`. Since `trs_rules` is also moving to Dev Tools DB, the FK constraint remains intact — no SQL changes to the queries themselves.

**4. `admin-service/src/services/simulation-logs.logic.service.ts`**  
- Review for any direct database name references and update.

**5. `frms-coe-lib` changes**  
- Same as above.

**6. Dev Tools DB migration scripts**  
- Add `CREATE TABLE simulation_logs (...)` schema.
- FK: `rule_id` → `trs_rules(id)` (both in same Dev Tools DB, FK remains valid).

[↑ Table of Contents](#table-of-contents)

---

### Shared Changes for All Dev Tools DB Moves

The following changes are required **once** and apply to all four tables above:

**`frms-coe-lib/src/config/database.config.ts`**  
- Add: `DEV_TOOLS = 'devTools'` to the `Database` enum.

**`frms-coe-lib/src/services/dbManager.ts`**  
- Add `devToolsConfig?: DBConfig` to `ManagerConfig`.
- Add `_devTools?: Pool` to `DatabaseManagerType`.
- Update `CreateStorageManager` to handle `Database.DEV_TOOLS`.

**`frms-coe-lib/src/builders/devToolsBuilder.ts` (new file)**  
- Implement a builder function following the same pattern as `configurationBuilder.ts`.
- Expose query methods for nodes, rule flow, rules, and simulation logs as needed.

**`frms-coe-lib/src/interfaces/database/DevToolsDB.ts` (new file)**  
- Define the `DevToolsDB` interface with the relevant methods.

**`frms-coe-lib/src/index.ts`**  
- Export the new `DevToolsDB` interface and builder.

**Environment / deployment configuration (all three services)**  
- Add `DEV_TOOLS_DB_HOST`, `DEV_TOOLS_DB_PORT`, `DEV_TOOLS_DB_NAME`, `DEV_TOOLS_DB_USER`, `DEV_TOOLS_DB_PASSWORD`, `DEV_TOOLS_DB_CERT_PATH` environment variables to admin-service `.env` and deployment configs (Helm values, docker-compose, etc.).

[↑ Table of Contents](#table-of-contents)

---

## Group 2: Move to Enrichment DB

### Table: `job_history`

**Affected endpoints:**

| Service | Method | Path |
|---------|--------|------|
| admin-service | POST | `/v1/admin/tcs/job/get/history/:offset/:limit` |
| connection-studio backend | POST | `/job/history` |

**Impact notes:** The admin-service endpoint JOINs `job_history` with `tcs_pull_jobs` and `tcs_push_jobs`. After moving `job_history` to the Enrichment DB, this JOIN across databases is no longer possible in a single SQL statement. The endpoint must be refactored to:
1. Fetch job history rows from Enrichment DB
2. Enrich with job metadata via an in-process JOIN (load job configs from Configuration DB separately and merge in application code)

**Files to change and what to change:**

**1. `admin-service/src/index.ts`**  
- Add `Database.ENRICHMENT` to the `CreateStorageManager` call.  
  *(Note: `Database.ENRICHMENT` already exists in frms-coe-lib's enum but is currently not connected in admin-service — verify whether admin-service already initialises enrichment.)*

**2. `admin-service/src/services/database.logic.service.ts`**  
- Add a `'enrichment'` case: `databaseManager._enrichment`.

**3. `admin-service/src/repositories/dataEnrichment/job.de.repository.ts`** (lines 242–299)  
- Change the `handlePostExecuteSqlStatement('configuration', ...)` call for the `job_history` SELECT to `handlePostExecuteSqlStatement('enrichment', ...)`.
- **Refactor the JOIN query**: The existing query JOINs `job_history` with `tcs_pull_jobs` and `tcs_push_jobs`. After the move, this cross-DB JOIN must be split:
  - Query 1 (Enrichment DB): `SELECT * FROM job_history WHERE tenant_id = $1 ORDER BY created_at DESC LIMIT $2 OFFSET $3`
  - Query 2 (Configuration DB): `SELECT id, endpoint_name, source_type FROM tcs_pull_jobs WHERE id = ANY($1)` and `SELECT id, endpoint_name FROM tcs_push_jobs WHERE id = ANY($1)` using the job IDs returned by Query 1
  - Merge in application service layer.

**4. `admin-service/src/services/job.logic.service.ts`** (or wherever history handler lives)  
- Update the `getJobHistory()` handler to perform the two-step fetch described above.
- Build the merged result set and return it in the same response shape to avoid breaking the API contract.

**5. `frms-coe-lib/src/builders/configurationBuilder.ts`** (lines 163–183)  
- The `insertJobHistory()` method currently runs against the configuration DB pool (`this._configuration`). Change it to run against the enrichment DB pool (`this._enrichment`).
- This means `insertJobHistory` must be moved out of `ConfigurationDB` and into `EnrichmentDB`.

**6. `frms-coe-lib/src/interfaces/database/ConfigurationDB.ts`** (lines 75–82)  
- Remove `insertJobHistory()` from the `ConfigurationDB` interface.

**7. `frms-coe-lib/src/interfaces/database/EnrichmentDB.ts`**  
- Add `insertJobHistory(tenantId, jobId, counts, processedCounts, exception, jobType): Promise<void>` to the `EnrichmentDB` interface.

**8. `frms-coe-lib/src/builders/enrichmentBuilder.ts`**  
- Implement `insertJobHistory()` using the `_enrichment` pool.

**9. All callers of `insertJobHistory()` in the DEMS/enrichment processing code**  
- Any service that calls `db.insertJobHistory(...)` currently resolves this through `ConfigurationDB`. After the move, it must resolve through `EnrichmentDB`. Locate all callers with: `grep -rn "insertJobHistory" /home/ak/workspace/sim-final-week/` and update each call site to use the enrichment database manager handle.

**10. `connection-studio/backend/src/job/job.controller.ts`** (lines 94–103) and `job.service.ts`  
- No changes needed to connection-studio itself — it calls admin-service via HTTP. The response shape from admin-service's history endpoint must remain identical.

**11. `connection-studio/backend/tcs-init.sql`** (lines 149–158)  
- Remove the `CREATE TABLE job_history` DDL. It moves to Enrichment DB migration scripts.

**12. Enrichment DB migration scripts**  
- Add `CREATE TABLE job_history (id SERIAL PK, tenant_id TEXT, job_id UUID, counts INTEGER, processed_counts INTEGER, exception TEXT, job_type TEXT, created_at TIMESTAMP DEFAULT NOW())`.

**13. Environment / deployment configuration (admin-service)**  
- Confirm `ENRICHMENT_DB_*` environment variables are already present in admin-service config. If not, add them.

[↑ Table of Contents](#table-of-contents)

---

## Impact Summary Matrix

| Table | Move To | Endpoints Impacted | Files Changed | Cross-DB Join Refactor Needed |
|-------|---------|-------------------|--------------|-------------------------------|
| `trs_nodes` | Dev Tools DB | 8 endpoints | 6 files + new DB infra | No |
| `trs_rule_flow` | Dev Tools DB | 8 endpoints | 5 files + new DB infra | No |
| `trs_rules` | Dev Tools DB | 15 endpoints | 6 files + new DB infra | No |
| `simulation_logs` | Dev Tools DB | 4 endpoints | 4 files + new DB infra | No |
| `job_history` | Enrichment DB | 2 endpoints | 10 files | Yes — JOIN split required |

[↑ Table of Contents](#table-of-contents)

---

## Consolidated File Change List

### admin-service

| File | Change Required |
|------|----------------|
| `src/index.ts` | Add `Database.DEV_TOOLS` and confirm `Database.ENRICHMENT` in `CreateStorageManager` |
| `src/services/database.logic.service.ts` | Add `'dev_tools'` and `'enrichment'` cases to the database router switch |
| `src/repositories/configuration/node.repository.ts` | Change DB handle from `'configuration'` to `'dev_tools'` |
| `src/repositories/configuration/rule-flow.repository.ts` | Change DB handle from `'configuration'` to `'dev_tools'` |
| `src/repositories/configuration/rule.repository.ts` | Change DB handle from `'configuration'` to `'dev_tools'` |
| `src/repositories/configuration/simulation-logs.repository.ts` | Change DB handle from `'configuration'` to `'dev_tools'` |
| `src/repositories/dataEnrichment/job.de.repository.ts` | Change `job_history` queries to `'enrichment'` handle; split cross-DB JOIN into two queries |
| `src/services/rule.logic.service.ts` | Review and update any hardcoded `'configuration'` DB name references |
| `src/services/rule-flow.logic.service.ts` | Review and update any hardcoded `'configuration'` DB name references |
| `src/services/simulation-logs.logic.service.ts` | Review and update any hardcoded `'configuration'` DB name references |
| `src/services/job.logic.service.ts` | Refactor job history handler for two-step cross-DB fetch and in-app merge |

### rule-studio

| File | Change Required |
|------|----------------|
| `database/init/01-create-tables.sql` | Remove `CREATE TABLE trs_nodes`, `trs_rule_flow`, `trs_rules` DDL (both duplicate blocks) |

### connection-studio

| File | Change Required |
|------|----------------|
| `backend/tcs-init.sql` | Remove `CREATE TABLE job_history` DDL (lines 149–158) |

### frms-coe-lib

| File | Change Required |
|------|----------------|
| `src/config/database.config.ts` | Add `DEV_TOOLS = 'devTools'` to `Database` enum |
| `src/services/dbManager.ts` | Add `devToolsConfig?: DBConfig` to `ManagerConfig`; add `_devTools?: Pool` to `DatabaseManagerType`; update `CreateStorageManager` |
| `src/interfaces/database/ConfigurationDB.ts` | Remove `insertJobHistory()` method from interface |
| `src/interfaces/database/EnrichmentDB.ts` | Add `insertJobHistory()` method to interface |
| `src/interfaces/database/DevToolsDB.ts` | **New file** — define `DevToolsDB` interface with node, rule flow, rules, and simulation log methods |
| `src/builders/configurationBuilder.ts` | Remove `insertJobHistory()` implementation |
| `src/builders/enrichmentBuilder.ts` | Add `insertJobHistory()` implementation |
| `src/builders/devToolsBuilder.ts` | **New file** — implement Dev Tools DB builder with all relevant query methods |
| `src/index.ts` | Export new `DevToolsDB` interface and `devToolsBuilder` |

### New infrastructure / migration scripts

| Asset | Change Required |
|-------|----------------|
| Dev Tools DB init SQL | `CREATE TABLE trs_nodes`, `trs_rule_flow`, `trs_rules`, `simulation_logs` with all indexes and FKs |
| Enrichment DB migration | `CREATE TABLE job_history` |
| Deployment env configs | Add `DEV_TOOLS_DB_*` env vars to admin-service; confirm `ENRICHMENT_DB_*` vars |

[↑ Table of Contents](#table-of-contents)
