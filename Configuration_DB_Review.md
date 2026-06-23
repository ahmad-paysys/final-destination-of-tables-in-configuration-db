# Configuration Database Review

**Date:** 2026-06-23  
**Scope:** `configuration` PostgreSQL database  
**Services Investigated:** admin-service, rule-studio (backend + database), connection-studio (backend), frms-coe-lib

---

## Executive Summary

The `configuration` database currently hosts tables that serve four distinct operational domains:

1. **Core configuration objects** — rule engine artifacts consumed at runtime by the Tazama processing stack
2. **Developer tooling** — rule authoring, flow design, and simulation state used only by Rule Studio
3. **Enrichment metadata** — job execution history that belongs with enrichment infrastructure
4. **Connection mapping metadata** — destination hierarchy tables that serve the Connection Studio UI but have no runtime consumer in the processing pipeline

The tables in this database were grown organically and the operational/business boundaries have blurred. This report documents the purpose, usage, and current state of every table to support the boundary-clarification exercise.

```mermaid
graph LR
    subgraph tables["All Tables in configuration DB"]
        direction TB
        t1[rule]
        t2[typology]
        t3[network_map]
        t4[tcs_config]
        t5[tcs_pull_jobs]
        t6[tcs_push_jobs]
        t7[tcs_cron_jobs]
        t8[trs_nodes]
        t9[trs_rule_flow]
        t10[trs_rules]
        t11[simulation_logs]
        t12[job_history]
        t13[tcs_destination_type_fields]
        t14[tcs_destination_type]
        t15[tcs_destination]
        t16[tazama_data_model_json]
        t17[trs_masking]
        t18[trs_simulation]
    end

    subgraph dest["Recommended Destinations"]
        direction TB
        cfg[("Configuration DB\n— keep as-is")]
        dev[("Dev Tools DB\n— new database")]
        enr[("Enrichment DB\n— existing")]
        drp["Drop\n— remove entirely"]
    end

    t1 & t2 & t3 & t4 & t5 & t6 & t7 & t16 --> cfg
    t8 & t9 & t10 & t11 --> dev
    t12 --> enr
    t13 & t14 & t15 & t17 & t18 --> drp

    classDef keep    fill:#d4edda,stroke:#3a7d52,color:#1a3d28,rx:6
    classDef devt    fill:#dbeafe,stroke:#3b6fd4,color:#1e3a6e,rx:6
    classDef enrichm fill:#fff3cd,stroke:#b08000,color:#5a3e00,rx:6
    classDef drop    fill:#f8d7da,stroke:#b02030,color:#5c0a14,rx:6
    classDef src     fill:#f3f5f8,stroke:#8a95a3,color:#2d3748,rx:4

    class cfg keep
    class dev devt
    class enr enrichm
    class drp drop
    class t1,t2,t3,t4,t5,t6,t7,t8,t9,t10,t11,t12,t13,t14,t15,t16,t17,t18 src
```

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Table-by-Table Analysis](#table-by-table-analysis)
   - [1. rule](#1-rule)
   - [2. typology](#2-typology)
   - [3. network\_map](#3-network_map)
   - [4. tcs\_config](#4-tcs_config)
   - [5. tcs\_pull\_jobs](#5-tcs_pull_jobs)
   - [6. tcs\_push\_jobs](#6-tcs_push_jobs)
   - [7. tcs\_cron\_jobs](#7-tcs_cron_jobs)
   - [8. trs\_nodes](#8-trs_nodes)
   - [9. trs\_rule\_flow](#9-trs_rule_flow)
   - [10. trs\_rules](#10-trs_rules)
   - [11. simulation\_logs](#11-simulation_logs)
   - [12. job\_history](#12-job_history)
   - [13. tcs\_destination\_type\_fields](#13-tcs_destination_type_fields)
   - [14. tcs\_destination\_type](#14-tcs_destination_type)
   - [15. tcs\_destination](#15-tcs_destination)
   - [16. tazama\_data\_model\_json](#16-tazama_data_model_json)
   - [17. trs\_masking](#17-trs_masking)
   - [18. trs\_simulation](#18-trs_simulation)
3. [Summary Table](#summary-table)

---

## Architecture Overview

All database access is centralised through the **admin-service**. Neither rule-studio nor connection-studio backends hold direct database connections to the `configuration` database — they proxy all operations via HTTP to the admin-service. The `frms-coe-lib` provides the `configurationBuilder`, which is instantiated inside the admin-service, and exposes typed query methods that run directly against the PostgreSQL pool.

```
Rule Studio Backend  ──HTTP──▶  Admin Service  ──pg pool──▶  configuration DB
Connection Studio Backend ──HTTP──▶  Admin Service  ──pg pool──▶  configuration DB
frms-coe-lib configurationBuilder (loaded by admin-service process)
```

[↑ Table of Contents](#table-of-contents)

---

## Table-by-Table Analysis

---

### 1. `rule`

**Category:** ✅ Needed in Configuration DB

**Purpose:**  
Stores the runtime rule configurations consumed by the rule-processor service. Each row contains a JSONB `configuration` column holding the full rule config (parameters, bands, exit conditions, timeframes). This table is the live production artefact that the Tazama processing pipeline reads on every transaction.

**Schema (from frms-coe-lib configurationBuilder):**  
`ruleId`, `ruleCfg`, `tenantId`, `configuration` (JSONB)

**Who writes it:**  
- admin-service — when a rule configuration is activated/deployed from the network map workflow
- rule-studio run-simulation service — TRUNCATE + INSERT during simulation seeding (ephemeral environment only)

**Who reads it:**  
- frms-coe-lib `getRuleConfig()` — called by the rule-processor service at transaction processing time
- admin-service — exposes CRUD endpoints for the Rule Studio UI

**Endpoints (admin-service):**

| Method | Path | Operation |
|--------|------|-----------|
| POST | `/v1/admin/configuration/rule` | Create rule config |
| GET | `/v1/admin/configuration/rule` | List rule configs |
| PUT | `/v1/admin/configuration/rule` | Update rule config |
| DELETE | `/v1/admin/configuration/rule` | Delete rule config |

**Relevant files:**
- `admin-service/src/repositories/configuration/rule.config.repository.ts`
- `frms-coe-lib/src/builders/configurationBuilder.ts` (line 54 — SELECT query)
- `rule-studio/backend/src/services/simulation-studio/generation-engine/run-simulation.service.ts` (lines 301–306 — simulation seeding)

[↑ Table of Contents](#table-of-contents)

---

### 2. `typology`

**Category:** ✅ Needed in Configuration DB

**Purpose:**  
Stores typology configurations consumed by the typology-processor service. Each row holds a JSONB `configuration` column with the full typology config (rules, weights, expression, workflow). This is a live runtime artefact.

**Schema:** `typologyId`, `typologyCfg`, `tenantId`, `configuration` (JSONB)

**Who writes it:**  
- admin-service — during typology activation/deployment
- rule-studio run-simulation service — TRUNCATE + INSERT during ephemeral simulation seeding

**Who reads it:**  
- frms-coe-lib `getTypologyConfig()` — called by the typology-processor at transaction time
- admin-service — CRUD endpoints for Rule Studio UI

**Endpoints (admin-service):**

| Method | Path | Operation |
|--------|------|-----------|
| POST | `/v1/admin/configuration/typology` | Create typology config |
| GET | `/v1/admin/configuration/typology` | List typology configs |
| PUT | `/v1/admin/configuration/typology` | Update typology config |
| DELETE | `/v1/admin/configuration/typology` | Delete typology config |

**Relevant files:**
- `admin-service/src/repositories/configuration/typology.config.repository.ts`
- `frms-coe-lib/src/builders/configurationBuilder.ts` (line 86 — SELECT query)
- `rule-studio/backend/src/services/simulation-studio/generation-engine/run-simulation.service.ts` (lines 301–306)

[↑ Table of Contents](#table-of-contents)

---

### 3. `network_map`

**Category:** ✅ Needed in Configuration DB

**Purpose:**  
Stores the active network map that defines how transaction types are routed to typologies and rules in the processing pipeline. The event-director reads this map on every incoming message. This is the central routing configuration artefact.

**Schema:** `active` (boolean), `configuration` (JSONB containing messages → typologies → rules tree), `tenantId`

**Who writes it:**  
- admin-service — activate/deactivate endpoints, wrapped in a database transaction
- rule-studio run-simulation service — TRUNCATE + INSERT during ephemeral simulation seeding

**Who reads it:**  
- frms-coe-lib `getNetworkMap()` — called by the event-director at runtime
- admin-service — CRUD + activate/deactivate endpoints

**Endpoints (admin-service):**

| Method | Path | Operation |
|--------|------|-----------|
| POST | `/v1/admin/configuration/network_map` | Create network map |
| GET | `/v1/admin/configuration/network_map` | List network maps |
| PUT | `/v1/admin/configuration/network_map` | Update network map |
| DELETE | `/v1/admin/configuration/network_map` | Delete network map |
| POST/PUT | (activate/deactivate sub-endpoints) | Toggle active flag atomically |

**Relevant files:**
- `admin-service/src/repositories/configuration/network.map.repository.ts` (lines 25–142)
- `admin-service/src/services/database.logic.service.ts` (lines 54–77 — transaction wrapping)
- `frms-coe-lib/src/builders/configurationBuilder.ts` (line 110 — SELECT query)
- `rule-studio/backend/src/services/simulation-studio/generation-engine/run-simulation.service.ts` (lines 301–306)

[↑ Table of Contents](#table-of-contents)

---

### 4. `tcs_config`

**Category:** ✅ Needed in Configuration DB

**Purpose:**  
The Transaction Configuration Schema (TCS) config table. Stores the schema definitions, endpoint mappings, DEMS function configurations, and content-type metadata for each transaction type version. This is the core configuration artefact for the DEMS (Data Enrichment Mapping Service) — it defines how incoming transaction messages are mapped and enriched.

**Schema:** `id`, `msg_fam`, `transaction_type`, `endpoint_path`, `version`, `content_type`, `schema` (JSONB), `mapping` (JSONB), `functions` (JSONB), `tenant_id`, `status`, `publishing_status`, `comments`

**Who writes it:**  
- admin-service — full CRUD + workflow status transitions
- connection-studio backend — proxies all writes through admin-service

**Who reads it:**  
- admin-service — read by `tcs-config.logic.service.ts` for DEMS configuration
- frms-coe-lib — indirectly via push/pull job lookups that join against this config
- connection-studio backend — proxies reads through admin-service

**Endpoints (admin-service):**

| Method | Path | Operation |
|--------|------|-----------|
| POST | `/v1/admin/tcs/config/write` | Create TCS config |
| GET | `/v1/admin/tcs/config/:id` | Fetch config by ID |
| POST | `/v1/admin/tcs/config/:offset/:limit` | List configs with pagination |
| PUT | `/v1/admin/tcs/config/:id/write` | Update config |
| PATCH | `/v1/admin/tcs/config/:id/publishing-status` | Update publishing status |
| PUT | `/v1/admin/tcs/config/status/:id` | Update lifecycle status |
| GET | `/v1/admin/tcs/config/related-transactions` | Get related transaction types |
| GET | `/v1/admin/config/transaction-types` | Get transaction types |
| GET | `/v1/admin/config/payload/:transactionType/:version` | Get payload schema |
| POST | `/v1/admin/tcs/config/:id/mapping` | Add mapping |
| DELETE | `/v1/admin/tcs/config/:id/mapping/:index` | Remove mapping |
| POST | `/v1/admin/tcs/config/:id/function` | Add function |
| DELETE | `/v1/admin/tcs/config/:id/function/:index` | Remove function |

**Endpoints (connection-studio backend — proxied):**

| Method | Path |
|--------|------|
| POST | `/config` |
| GET | `/config/:id` |
| PUT | `/config/:id` |
| PATCH | `/config/update/status/:id` |
| PATCH | `/config/:id/publishing-status` |
| POST | `/config/:offset/:limit` |
| POST/DELETE | `/config/:id/mapping`, `/config/:id/function` |

**Relevant files:**
- `admin-service/src/repositories/configuration/tcs.config.repository.ts` (lines 39–150+)
- `admin-service/src/services/tcs-config.logic.service.ts`
- `connection-studio/backend/src/config/config.controller.ts` (lines 46–296)
- `connection-studio/backend/src/config/config.repository.ts` (lines 1–179)
- `connection-studio/backend/src/services/admin-service-client.service.ts`
- `connection-studio/backend/tcs-init.sql` (defines the `config` table — note: locally named `config`, not `tcs_config`)

[↑ Table of Contents](#table-of-contents)

---

### 5. `tcs_pull_jobs`

**Category:** ✅ Needed in Configuration DB

**Purpose:**  
Stores configuration for data pull jobs — HTTP or SFTP-sourced enrichment data ingestion tasks. Each record defines a source endpoint, connection credentials (encrypted JSONB), file paths, destination table, mode (append/replace), and links to a cron schedule. Used by DEMS to know how to pull enrichment data on a schedule.

**Schema:** `id` (UUID), `tenant_id`, `endpoint_name`, `schedule_id` (FK → tcs_cron_jobs), `source_type` (HTTP/SFTP), `description`, `connection` (JSONB), `file` (JSONB), `table_name`, `mode`, `version`, `status`, `publishing_status`, `comments`

**Who writes it:**  
- admin-service — create/update endpoints
- connection-studio backend — proxies through admin-service

**Who reads it:**  
- frms-coe-lib `getJobId()` — looks up pull jobs by id and tenant
- admin-service — CRUD + status/activation endpoints

**Endpoints (admin-service):**

| Method | Path | Operation |
|--------|------|-----------|
| POST | `/v1/admin/tcs/pull/create` | Create pull job |
| GET | `/v1/admin/tcs/job/get/:id` | Get job by ID |
| POST | `/v1/admin/tcs/job/get/all/:offset/:limit` | List all jobs |
| GET | `/v1/admin/tcs/job/get/status` | Filter by status |
| PUT | `/v1/admin/tcs/job/update/activation/:id` | Toggle activation |
| PUT | `/v1/admin/tcs/job/update/status/:id` | Update lifecycle status |
| PUT | `/v1/admin/tcs/job/update/:id` | Update job config |

**Relevant files:**
- `admin-service/src/repositories/dataEnrichment/job.de.repository.ts` (lines 80–299+)
- `frms-coe-lib/src/builders/configurationBuilder.ts` (line 153 — SELECT by id/tenant)
- `connection-studio/backend/src/job/job.controller.ts` (lines 56–64, 105–141)
- `connection-studio/backend/src/job/job.service.ts` (lines 189–288)
- `connection-studio/backend/tcs-init.sql` (lines 103–127)

[↑ Table of Contents](#table-of-contents)

---

### 6. `tcs_push_jobs`

**Category:** ✅ Needed in Configuration DB

**Purpose:**  
Stores configuration for data push jobs — defines the output path and mode for how enriched data is pushed to downstream endpoints (DEAPI). Referenced at runtime by frms-coe-lib when determining where to route processed enrichment output.

**Schema:** `id` (UUID), `tenant_id`, `endpoint_name`, `path`, `mode`, `table_name`, `description`, `version`, `status`, `publishing_status`, `comments`

**Who writes it:**  
- admin-service, connection-studio backend (proxied)

**Who reads it:**  
- frms-coe-lib `getPathPushJob()` and `getDefaultPushJob()` — called at transaction processing time to route enrichment output to DEAPI
- admin-service — CRUD endpoints

**Endpoints (admin-service):**

| Method | Path | Operation |
|--------|------|-----------|
| POST | `/v1/admin/tcs/push/create` | Create push job |
| GET | `/v1/admin/tcs/job/get/:id` | Get job by ID (shared with pull) |
| PUT | `/v1/admin/tcs/job/update/:id` | Update job |
| PUT | `/v1/admin/tcs/job/update/status/:id` | Update status |

**Relevant files:**
- `admin-service/src/repositories/dataEnrichment/job.de.repository.ts` (lines 136–299+)
- `frms-coe-lib/src/builders/configurationBuilder.ts` (lines 122, 145 — SELECT by path/tenant and default)
- `connection-studio/backend/src/job/job.controller.ts` (lines 46–54)
- `connection-studio/backend/src/job/job.service.ts` (lines 146–187)
- `connection-studio/backend/tcs-init.sql` (lines 129–147)

[↑ Table of Contents](#table-of-contents)

---

### 7. `tcs_cron_jobs`

**Category:** ✅ Needed in Configuration DB

**Purpose:**  
Stores cron schedule definitions used by pull jobs. Each record defines a schedule (cron expression), iteration count, and lifecycle status. Pull jobs reference these schedules via foreign key. DEMS uses these records to know when to trigger pull jobs.

**Schema:** `id` (UUID), `tenant_id`, `name`, `cron`, `iterations`, `status`, `comments`

**Who writes it:**  
- admin-service, connection-studio backend (proxied)

**Who reads it:**  
- frms-coe-lib — via JOIN with `tcs_pull_jobs` in `getJobId()` (line 154 configurationBuilder)
- admin-service — CRUD endpoints

**Endpoints (admin-service):**

| Method | Path | Operation |
|--------|------|-----------|
| POST | `/v1/admin/tcs/schedule/create` | Create schedule |
| GET | `/v1/admin/tcs/schedule/:id` | Get schedule |
| PUT | `/v1/admin/tcs/schedule/update/:id` | Update schedule |
| POST | `/v1/admin/tcs/schedule/get/all/:offset/:limit` | List schedules |
| GET | `/v1/admin/tcs/schedule/get/status` | Filter by status |
| PUT | `/v1/admin/tcs/schedule/update/status/:id` | Update status |

**Relevant files:**
- `admin-service/src/repositories/dataEnrichment/cron.de.repository.ts` (lines 10–150+)
- `frms-coe-lib/src/builders/configurationBuilder.ts` (line 154 — JOIN with tcs_pull_jobs)
- `connection-studio/backend/src/scheduler/scheduler.controller.ts` (lines 28–127)
- `connection-studio/backend/src/scheduler/scheduler.service.ts`
- `connection-studio/backend/tcs-init.sql` (lines 90–101)

[↑ Table of Contents](#table-of-contents)

---

### 8. `trs_nodes`

**Category:** 🔄 Suggested Move → Dev Tools DB

**Purpose:**  
Stores node definitions (as JSONB blobs) used in the Rule Studio rule-flow visual builder. Nodes represent the building blocks of rule logic flows in the drag-and-drop UI. These are development-time artefacts — they support the UI authoring experience and have no runtime consumption by the Tazama processing pipeline.

**Schema:** `id`, `node_json` (JSONB), `tenant_id`, `created_by`, `order`

**Who writes it:**  
- admin-service only — via node management endpoints

**Who reads it:**  
- admin-service, proxied by rule-studio backend — used exclusively by the Rule Studio UI to populate the node palette for rule flow editing

**Endpoints (admin-service):**

| Method | Path | Operation |
|--------|------|-----------|
| GET | `/v1/admin/nodes` | List all nodes |
| POST | `/v1/admin/nodes/create` | Create a node |
| DELETE | `/v1/admin/nodes/:nodeId` | Delete a node |
| POST | `/v1/admin/nodes/query` | Execute a custom query |

**Rule Studio proxied endpoints:**
- `GET /nodes`, `POST /nodes/create`, `DELETE /nodes/:nodeId`, `POST /nodes/execute-query`

**Relevant files:**
- `admin-service/src/repositories/configuration/node.repository.ts` (lines 5–55)
- `rule-studio/backend/src/services/nodes/nodes.controller.ts`
- `rule-studio/database/init/01-create-tables.sql` (lines 52–61, 115–124 — schema definition)

**Assessment:** No runtime consumer. Purely a UI development tool. Should move to Dev Tools DB.

[↑ Table of Contents](#table-of-contents)

---

### 9. `trs_rule_flow`

**Category:** 🔄 Suggested Move → Dev Tools DB

**Purpose:**  
Stores the visual flow diagrams and test case flow definitions for rules created in Rule Studio. Contains base64-encoded TypeScript files and JSON flow graphs generated by the rule builder and test-case builder UIs. This is source-control-like state for the authoring process, not a runtime configuration.

**Schema:** `id`, `rule_id` (FK), `flow_json_rule_builder` (JSONB), `ts_file_base64_rule_builder`, `flow_json_test_case` (JSONB), `ts_file_base64_test_case`, `tenant_id`, `status_rule_builder`, `status_test_case`

**Who writes it:**  
- admin-service — create/update via rule flow endpoints, called by Rule Studio

**Who reads it:**  
- admin-service, proxied by rule-studio backend — used by Rule Studio UI to display and edit rule flows. No Tazama runtime processor reads this table.

**Endpoints (admin-service):**

| Method | Path | Operation |
|--------|------|-----------|
| POST | `/v1/admin/trs/rule-flow/:id` | Create rule flow |
| GET | `/v1/admin/trs/rule-flow/:ruleId` | Get rule flow |
| GET | `/v1/admin/trs/rule-flow/status/:ruleId` | Get flow status |
| PUT | `/v1/admin/trs/rule-flow/:id` | Update rule flow |

**Relevant files:**
- `admin-service/src/repositories/configuration/rule-flow.repository.ts` (lines 47–120)
- `admin-service/src/services/rule-flow.logic.service.ts`
- `rule-studio/backend/src/services/rules/rules.controller.ts` (lines 211–293)
- `rule-studio/database/init/01-create-tables.sql` (lines 3–16, 66–79)

**Assessment:** Authoring-only. No runtime consumer. Should move to Dev Tools DB.

[↑ Table of Contents](#table-of-contents)

---

### 10. `trs_rules`

**Category:** 🔄 Suggested Move → Dev Tools DB

**Purpose:**  
Stores the rule metadata records managed through Rule Studio — rule name, type, description, linked rule config ID, lifecycle status, publishing status, versioning, and raw JSON rule request. This is the working state of rules under development/review. It is distinct from the `rule` table: `trs_rules` tracks the authoring lifecycle; `rule` holds the deployed runtime config consumed by the rule-processor.

**Schema:** `id`, `rule_name`, `rule_type`, `rule_config_id`, `description`, `tenant_id`, `txtp`, `version`, `status`, `publishing_status`, `updated_by`, `rulerequest` (JSONB), `txtp_version`, `comments`, `metadata` (JSONB)

**Who writes it:**  
- admin-service — full CRUD + clone + status update

**Who reads it:**  
- admin-service, proxied by Rule Studio backend — exclusively UI-facing. No Tazama runtime service reads `trs_rules`.

**Endpoints (admin-service):**

| Method | Path | Operation |
|--------|------|-----------|
| POST | `/v1/admin/trs/rule` | Create rule |
| POST | `/v1/admin/trs/rules/:offset/:limit` | List rules |
| GET | `/v1/admin/trs/rules/:id` | Get rule by ID |
| PUT | `/v1/admin/trs/rule/:ruleId` | Update rule |
| POST | `/v1/admin/trs/rule/clone/:ruleId` | Clone rule |
| PUT | `/v1/admin/trs/rule/updateStatus/:ruleId` | Update status |
| GET | `/v1/admin/trs/rule-ids` | Get rule IDs |
| GET | `/v1/admin/trs/rule-configuration/:ruleId` | Get linked config |

**Relevant files:**
- `admin-service/src/repositories/configuration/rule.repository.ts` (lines 6–150+)
- `admin-service/src/services/rule.logic.service.ts`
- `rule-studio/backend/src/services/rules/rules.controller.ts` (lines 107–354)
- `rule-studio/database/init/01-create-tables.sql` (lines 19–38, 82–101)

**Assessment:** Authoring lifecycle management only. Should move to Dev Tools DB.

[↑ Table of Contents](#table-of-contents)

---

### 11. `simulation_logs`

**Category:** 🔄 Suggested Move → Dev Tools DB

**Purpose:**  
Stores simulation execution logs associated with specific rules. Used by Rule Studio to show developers the results of running simulations against a rule configuration. Strictly a developer feedback artefact — the Tazama production pipeline never reads or writes this table.

**Schema:** `id`, `rule_id` (FK → trs_rules), `log_data` (JSONB), `tenant_id`, `created_at`

**Who writes it:**  
- admin-service — `POST /v1/admin/simulation-logs/insert`

**Who reads it:**  
- admin-service, proxied by Rule Studio backend — `GET /v1/admin/simulation-logs/:ruleId` to display in the Rule Studio UI

**Endpoints (admin-service):**

| Method | Path | Operation |
|--------|------|-----------|
| POST | `/v1/admin/simulation-logs/insert` | Insert log entry |
| GET | `/v1/admin/simulation-logs/:ruleId` | Get logs for rule |

**Relevant files:**
- `admin-service/src/repositories/configuration/simulation-logs.repository.ts` (lines 7–124)
- `admin-service/src/services/simulation-logs.logic.service.ts`
- `rule-studio/backend/src/services/simulation-logs/simulation-logs.controller.ts` (lines 19–65)

**Assessment:** Dev tooling only. Should move to Dev Tools DB.

[↑ Table of Contents](#table-of-contents)

---

### 12. `job_history`

**Category:** 🔄 Suggested Move → Enrichment DB

**Purpose:**  
Records the execution history of pull and push jobs — counts, processed counts, exceptions, and job type. This is an audit/observability table for the enrichment data pipeline. It is JOINed with `tcs_pull_jobs` and `tcs_push_jobs` and written by frms-coe-lib's `insertJobHistory()` which is called from the DEMS enrichment processing path.

**Schema:** `id` (SERIAL), `tenant_id`, `job_id` (UUID), `counts`, `processed_counts`, `exception`, `job_type`, `created_at`

**Who writes it:**  
- frms-coe-lib `insertJobHistory()` — called from the DEMS/enrichment processing runtime (configurationBuilder.ts line 177)

**Who reads it:**  
- admin-service — `POST /v1/admin/tcs/job/get/history/:offset/:limit` (JOINs with tcs_pull_jobs and tcs_push_jobs)
- connection-studio backend — `POST /job/history` (proxied)

**Endpoints (admin-service):**

| Method | Path | Operation |
|--------|------|-----------|
| POST | `/v1/admin/tcs/job/get/history/:offset/:limit` | Paginated job history |

**Relevant files:**
- `admin-service/src/repositories/dataEnrichment/job.de.repository.ts` (lines 242–299)
- `frms-coe-lib/src/builders/configurationBuilder.ts` (lines 163–183 — insertJobHistory implementation)
- `frms-coe-lib/src/interfaces/database/ConfigurationDB.ts` (lines 75–82 — interface definition)
- `connection-studio/backend/src/job/job.controller.ts` (line 94–103)
- `connection-studio/backend/tcs-init.sql` (lines 149–158)

**Assessment:** Written by enrichment runtime, not configuration management. JOINs are for history UI only and can be accommodated by cross-DB queries or an API call. Should move to Enrichment DB.

[↑ Table of Contents](#table-of-contents)

---

### 13. `tcs_destination_type_fields`

**Category:** ❌ Not Needed — Drop from DB

**Purpose:**  
Stores field definitions for each destination type collection. Defines the schema of data fields (name, type, parent, serial order) that belong to each `destination_type`. Seeded with 25 hardcoded field definitions at initialisation. This is static UI scaffold data — it describes a fixed field hierarchy for the Connection Studio mapping UI and has no runtime consumer in the Tazama processing pipeline.

**Schema:** `field_id` (SERIAL PK), `name`, `field_type`, `parent_id` (self-referencing FK for nested fields), `serial_no`, `collection_id` (FK → destination_type), `tenant_id`

**Who writes it:**  
- Seeded from `tcs-init.sql` at database initialisation only
- connection-studio backend — `POST /tazama-data-model/destination-types/:destinationTypeId/fields` (rarely used post-seed)

**Who reads it:**  
- connection-studio backend — to populate the field selector UI

**Relevant files:**
- `connection-studio/backend/tcs-init.sql` (lines 22–69)
- `connection-studio/backend/src/services/admin-service-client.service.ts` (lines 947–964)

**Assessment:** This is static seed data for a UI component that has no bearing on the Tazama runtime. The data it holds is essentially a hardcoded schema descriptor. It does not belong in the configuration DB and should be dropped (with the field definitions moved to application-level constants or config files if the Connection Studio UI still needs them).

[↑ Table of Contents](#table-of-contents)

---

### 14. `tcs_destination_type`

**Category:** ❌ Not Needed — Drop from DB

**Purpose:**  
Maps collection types to two hardcoded destination names (`transactionDetails` → `tazama_data_model`, `redis` → `tazama_redis_cache`). Seeded with exactly 2 rows at initialisation. No runtime process in the Tazama pipeline queries this table — it exists only to support the Connection Studio field mapping UI scaffolding.

**Schema:** `destination_type_id` (SERIAL PK), `collection_type`, `name`, `destination_id` (FK → destination), `tenant_id`

**Who writes it:**  
- Seeded from `tcs-init.sql` only

**Who reads it:**  
- connection-studio backend UI scaffolding — existence checks via `AdminServiceClient.destinationTypeExists()` (line 936)

**Relevant files:**
- `connection-studio/backend/tcs-init.sql` (lines 10–20, seed data lines 40–42)
- `connection-studio/backend/src/services/admin-service-client.service.ts` (lines 919–945)

**Assessment:** Two hardcoded rows of UI scaffold data. Should be dropped from the database; any UI logic that references these values should be refactored to use constants.

[↑ Table of Contents](#table-of-contents)

---

### 15. `tcs_destination`

**Category:** ❌ Not Needed — Drop from DB

**Purpose:**  
Root lookup table in the destination hierarchy, defining the two destination systems: `tazama_data_model` and `tazama_redis_cache`. Contains exactly 2 rows, written only at database initialisation. No runtime service in the Tazama processing stack reads this table.

**Schema:** `destination_id` (SERIAL PK), `destination_name`, `created_at`, `updated_at`

**Seed data:** Row 1 = `tazama_data_model`, Row 2 = `tazama_redis_cache`

**Who writes it:**  
- Only via database initialisation/seed (tcs-init.sql lines 36–38)

**Who reads it:**  
- connection-studio backend — via JOIN through destination_type lookups (UI scaffolding only)

**Relevant files:**
- `connection-studio/backend/tcs-init.sql` (lines 3–8, seed lines 36–38)

**Assessment:** Two static rows of seed data that represent hardcoded system constants. These values (`tazama_data_model`, `tazama_redis_cache`) are better represented as application-level constants. Should be dropped along with its child tables `tcs_destination_type` and `tcs_destination_type_fields`.

[↑ Table of Contents](#table-of-contents)

---

### 16. `tazama_data_model_json`

**Category:** 🔍 Investigate → Recommended: Configuration DB

**Purpose:**  
Stores the full Tazama data model as a JSONB document, keyed by tenant. This JSON document defines the canonical data model used by Connection Studio to drive the field mapping UI (which fields exist, their types, and how they relate to transaction message structures). It is authored once and queried by the Connection Studio UI.

**Schema:** `tenant_id`, `data_model_json` (JSONB), `created_at`, `updated_at`

**Who writes it:**  
- admin-service — `PUT /v1/admin/tcs/data-model/json` (upsert with ON CONFLICT on tenant_id)
- connection-studio backend — `PUT /tazama-data-model/json` (proxied)

**Who reads it:**  
- admin-service — `GET /v1/admin/tcs/data-model/json`
- connection-studio backend — `GET /tazama-data-model/json` (proxied)
- admin-service `data-model.logic.service.ts` — also has a "clone from default tenant" fallback for new tenants

**Endpoints (admin-service):**

| Method | Path | Operation |
|--------|------|-----------|
| GET | `/v1/admin/tcs/data-model/json` | Retrieve data model JSON |
| PUT | `/v1/admin/tcs/data-model/json` | Upsert data model JSON |

**Relevant files:**
- `admin-service/src/repositories/configuration/data-model.repository.ts` (lines 7–50)
- `admin-service/src/services/data-model.logic.service.ts`
- `admin-service/src/app.controller.ts` (lines 1615–1662)
- `connection-studio/backend/src/tazama-data-model/tazama-data-model.controller.ts` (lines 18–86)
- `connection-studio/backend/src/tazama-data-model/tazama-data-model.repository.ts` (lines 1–31)

**Assessment:** Configuration metadata for the Connection Studio field mapping UI. Should stay in Configuration DB. Note: the previously investigated `tcs_destination_type_fields`, `tcs_destination_type`, and `tcs_destination` tables are being dropped — `tazama_data_model_json` is independent of that hierarchy and is not affected.

[↑ Table of Contents](#table-of-contents)

---

### 17. `trs_masking`

**Category:** ❌ Not Needed — Drop from DB

**Purpose:**  
Part of the old simulation structure (pre-simulation-studio). Was used to store masking configurations for simulation data. The current codebase has zero references to this table across admin-service, rule-studio, connection-studio, and frms-coe-lib source files. No active code reads or writes it.

**Relevant files:** None found.

**Assessment:** Dead table from a superseded simulation architecture. Safe to drop.

[↑ Table of Contents](#table-of-contents)

---

### 18. `trs_simulation`

**Category:** ❌ Not Needed — Drop from DB

**Purpose:**  
Part of the old simulation structure. The name `trs_simulation` appears only once in a test spec comment in rule-studio, not in any active production code. The current simulation system uses `trs_simulation_suites`, `trs_suite_generations`, `trs_simulation_runs`, and `trs_simulation_run_results` — all of which live in the `simulation` database, not `configuration`.

**Relevant files:** `rule-studio/backend/test/services/fetch-from-dlh.service.spec.ts` (line 114 — test comment only, not active code)

**Assessment:** Dead table from a superseded simulation architecture. Safe to drop.

[↑ Table of Contents](#table-of-contents)

---

## Summary Table

| Table | Current DB | Recommended Location | Rationale |
|-------|-----------|---------------------|-----------|
| `rule` | configuration | ✅ Configuration DB | Runtime config consumed by rule-processor |
| `typology` | configuration | ✅ Configuration DB | Runtime config consumed by typology-processor |
| `network_map` | configuration | ✅ Configuration DB | Runtime routing config consumed by event-director |
| `tcs_config` | configuration | ✅ Configuration DB | DEMS transaction schema config |
| `tcs_pull_jobs` | configuration | ✅ Configuration DB | Enrichment pull job config, read at runtime |
| `tcs_push_jobs` | configuration | ✅ Configuration DB | Enrichment push routing, read at runtime |
| `tcs_cron_jobs` | configuration | ✅ Configuration DB | Cron schedules for pull jobs |
| `trs_nodes` | configuration | 🔄 Dev Tools DB | Rule Studio UI authoring only |
| `trs_rule_flow` | configuration | 🔄 Dev Tools DB | Rule Studio UI authoring only |
| `trs_rules` | configuration | 🔄 Dev Tools DB | Rule authoring lifecycle only |
| `simulation_logs` | configuration | 🔄 Dev Tools DB | Developer simulation feedback only |
| `job_history` | configuration | 🔄 Enrichment DB | Written by enrichment runtime |
| `tcs_destination_type_fields` | configuration | ❌ Drop | Static UI scaffold seed data, no runtime consumer |
| `tcs_destination_type` | configuration | ❌ Drop | Two hardcoded rows of UI scaffold, no runtime consumer |
| `tcs_destination` | configuration | ❌ Drop | Two hardcoded rows of UI scaffold, values better as constants |
| `tazama_data_model_json` | configuration | ✅ Configuration DB | Data model definition for Connection Studio UI |
| `trs_masking` | configuration | ❌ Drop | Zero references, old simulation structure |
| `trs_simulation` | configuration | ❌ Drop | Zero references, old simulation structure |

[↑ Table of Contents](#table-of-contents)
