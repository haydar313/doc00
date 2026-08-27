# 🚀 Cortex Objects Deployment on Snowflake

This guide explains how to deploy different Snowflake Cortex objects using the **dbt-fmk CI/CD framework** and a declarative YAML configuration. Registering a deployed object on an MCP Server is one of the supported deployment targets. This is available from April 2026.

!!! info "Prerequisites"
    - A GitHub repository following the `*-mcp-servers` naming pattern (e.g. `ict-mcp-servers`)
    - **dbt-fmk** CI/CD pipeline configured

---

## 📦 Supported Object Types

The deployment framework supports **5 object types**, each serving a different purpose in the MCP Server ecosystem:

| Object Type | Purpose | Deployment Method |
|------------|---------|-------------------|
| **CORTEX SEARCH SERVICE** | Full-text semantic search index | `SP_DEPLOY_CORTEX_OBJECT` governance procedure |
| **AGENT** | Conversational AI assistant | `SP_DEPLOY_CORTEX_OBJECT` governance procedure |
| **SEMANTIC VIEW** | Business-layer data model for analytics | `SYSTEM$CREATE_SEMANTIC_VIEW_FROM_YAML` + `SP_UPDATE_MCP_SERVER_TOOLS` |
| **FUNCTION** | Reusable SQL/JavaScript computation | Direct CI/CD execution with audit log |
| **PROCEDURE** | Data operations & ETL logic | Direct CI/CD execution with audit log |

---

## 🗂️ Repository Structure

Each MCP server project repository should follow this structure:

```text
my-domain-mcp-servers/
├── .github/
│   └── json_schema/
│       └── cortex_objects_schema.json    # YAML validation schema
├── .vscode/
│   └── settings.json                     # IDE schema mapping
└── snowflake/
    └── mcp_server_{domain}_main/         # or project-specific naming
        ├── agent.yml                     # Agent definitions
        ├── cortex_search_service.yml     # Search service definitions
        ├── function.yml                  # Function definitions
        ├── procedure.yml                 # Procedure definitions
        ├── semantic_view.yml             # Semantic view registration
        └── semantic_view_yaml/           # Semantic view YAML definitions
            └── MY_SEMANTIC_VIEW.yaml
```

!!! tip "Single vs. Multiple Files"
    You can split objects into individual YAML files (one per type) or combine them into a single file. Use separate files for clarity and granular delta detection.

---

## 📝 YAML Contract

Each configuration file is a YAML mapping with an `objects` list.

### Top-Level Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `mcp_server_name` | string | Conditional | MCP server name, following `MCP_SERVER_<domain>_<project>` (no env suffix). Required when any object sets `is_add_into_mcp_server: true`. |
| `schema` | string | No | Default schema for objects in the file (falls back to `ELT_FRAMEWORK_DOMAIN_NAME`). |
| `is_deploy_to_prod` | bool | No | Whether this file is deployed on `--target prod`. Defaults to `false` — prod deployment is **opt-in**. When `false`, every object in the file is skipped on prod (no deploy, no removed-object drop). |
| `is_deploy_to_stage` | bool | No | Whether this file is deployed on `--target stage`. Defaults to `true` — stage deployment is **opt-out**. Set to `false` to **drop** every declared object in the file on stage (so disabling stage deployment removes what was previously deployed). Semantic views are not auto-dropped. |
| `objects` | list | **Yes** | Non-empty list of Cortex objects to deploy. |

### Common Object Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `object_type` | string | **Yes** | One of: `CORTEX SEARCH SERVICE`, `AGENT`, `SEMANTIC VIEW`, `FUNCTION`, `PROCEDURE` |
| `schema` | string | No | Per-object schema override (inherits from top-level if omitted) |
| `object_name` | string | Depends | **Required** for all types except `SEMANTIC VIEW`. Must use its per-type prefix (see below) |
| `ddl_sql` | string | Depends | **Required** for all types except `SEMANTIC VIEW`. Must create the object with a canonical `DB_CORTEX.<SCHEMA>.<NAME>` fully qualified name |
| `folder_path` | string | Depends | **Required** for `SEMANTIC VIEW` only |
| `is_add_into_mcp_server` | boolean | No | Per-object, default `false`. The single trigger that registers the object on the MCP server |
| `mcp_server_name` | string | No | Per-object override of the top-level MCP server name |

#### `object_name` prefixes

| Object Type | Prefix |
|------------|--------|
| `AGENT` | `AG_` |
| `CORTEX SEARCH SERVICE` | `CS_` |
| `FUNCTION` | `FN_` |
| `PROCEDURE` | `SP_` |

!!! warning "Use the canonical `DB_CORTEX` FQN in DDL"
    `ddl_sql` must create the object with the canonical fully qualified name `DB_CORTEX.<SCHEMA>.<NAME>`. The framework rewrites the `DB_CORTEX` database with the correct env suffix (`_S`/`_STAGE`/`_LAB`) on every `<DB>.<SCHEMA>.<NAME>` reference — including inner references such as a Cortex Agent's `semantic_view`. An already-suffixed database (e.g. `DB_CORTEX_S`) is **rejected**.

!!! tip "Registering objects on the MCP server"
    `is_add_into_mcp_server` (per-object, default `false`) is the single trigger for MCP registration and works for every object type: `SEMANTIC VIEW` → `CORTEX_ANALYST_MESSAGE`, `CORTEX SEARCH SERVICE` → `CORTEX_SEARCH`, `AGENT` → `CORTEX_AGENT_RUN`, `FUNCTION`/`PROCEDURE` → `SYSTEM_EXECUTE_SQL`. Top-level `mcp_server_name` is required when any object opts in.

---

## 🔧 Object Type Reference

### 🔍 Cortex Search Service

Creates a full-text searchable index for semantic search capabilities.

```yaml
mcp_server_name: MCP_SERVER_ICT_MAIN
schema: ICT
objects:
  - object_type: CORTEX SEARCH SERVICE
    object_name: CS_ICT_CUSTOMERS
    is_add_into_mcp_server: true
    ddl_sql: |
      CREATE OR REPLACE CORTEX SEARCH SERVICE DB_CORTEX.ICT.CS_ICT_CUSTOMERS
      ON COLUMNS (
        CUSTOMER_ID INDEXED WITH FULL TEXT,
        CUSTOMER_NAME INDEXED WITH FULL TEXT,
        EMAIL INDEXED WITH FULL TEXT,
        PHONE INDEXED WITH FULL TEXT
      )
```

**Deployment:** via `DB_CORTEX.ADMIN.SP_DEPLOY_CORTEX_OBJECT` stored procedure.  
**Removal:** via `DB_CORTEX.ADMIN.SP_DROP_CORTEX_OBJECT` when removed from snapshot.

---

### 🤖 Agent

Defines a Cortex Agent for conversational AI interactions.

```yaml
mcp_server_name: MCP_SERVER_ICT_MAIN
schema: ICT
objects:
  - object_type: AGENT
    object_name: AG_ICT_ASSISTANT
    is_add_into_mcp_server: true
    ddl_sql: |
      CREATE OR REPLACE AGENT DB_CORTEX.ICT.AG_ICT_ASSISTANT
      USER_COMMUNICATION_ON_CHAT = true
      INSTRUCTIONS = 'You are a ICT assistant. Help users with customer information queries.'
```

**Deployment:** via `DB_CORTEX.ADMIN.SP_DEPLOY_CORTEX_OBJECT` stored procedure.  
**Removal:** via `DB_CORTEX.ADMIN.SP_DROP_CORTEX_OBJECT` when removed from snapshot.

!!! warning "Agent SPECIFICATION rules"
    When an agent uses `FROM SPECIFICATION '…'`, the spec block must be delimited by a **single quote** `'` (not `$$` or `"`) and contain no `'` inside. See [Agent rules](#-agent-rules) for the full set of CI-validated constraints (naming, tool names, `tool_resources`, Snowflake Intelligence).

---

### 📊 Semantic View

Registers a business-layer data model as a tool on the MCP Server. Unlike other objects, semantic views are defined in **separate YAML files** inside a folder.

#### Registration Config

```yaml
mcp_server_name: MCP_SERVER_ICT_MAIN
schema: ICT
objects:
  - object_type: SEMANTIC VIEW
    is_add_into_mcp_server: true
    folder_path: ./semantic_view_yaml
```

#### Semantic View Definition (in `semantic_view_yaml/` folder)

Each `.yaml` file describes one semantic view:

```yaml
name: ELT_FRAMEWORK_PIPELINE_MONITORING
description: >
  Monitoring of ELT framework data pipelines in Snowflake global,
  including EL, DBT jobs and airflow dag/tasks runs.
tables:
  - name: AIRFLOW_DAGS
    description: Metadata about Airflow DAGs.
    base_table:
      database: DB_MONITORING
      schema: CENTRAL_AIRFLOW_MONITORING
      table: AIRFLOW_DAGS
    dimensions:
      - name: DAG_ID
        description: Unique identifier for a DAG.
        expr: DAG_ID
        data_type: VARCHAR(16777216)
    time_dimensions:
      - name: LAST_PARSED_TIME
        description: Last time the DAG was parsed.
        expr: LAST_PARSED_TIME
        data_type: TIMESTAMP_NTZ(9)
    facts:
      - name: MAX_ACTIVE_RUNS
        expr: MAX_ACTIVE_RUNS
        data_type: NUMBER(19,0)
```

!!! note "Semantic View Rules"
    - `folder_path` is **relative** to the YAML config file location
    - One semantic view definition file per view
    - The file `name` field must match the file stem (e.g. `MY_VIEW.yaml` → `name: MY_VIEW`)

**Deployment:**

1. Each `.yaml` file is registered via `SYSTEM$CREATE_SEMANTIC_VIEW_FROM_YAML`
2. After creation, the view is registered as a tool via `DB_CORTEX.ADMIN.SP_UPDATE_MCP_SERVER_TOOLS`

---

### ⚡ Function

Deploys a reusable SQL or JavaScript user-defined function.

```yaml
mcp_server_name: MCP_SERVER_ICT_MAIN
schema: ICT
objects:
  - object_type: FUNCTION
    object_name: FN_GET_CUSTOMER_SCORE
    ddl_sql: |
      CREATE OR REPLACE FUNCTION DB_CORTEX.ICT.FN_GET_CUSTOMER_SCORE(customer_id NUMBER)
      RETURNS NUMBER
      LANGUAGE JAVASCRIPT
      STRICT
      AS $$
      return customer_id * 1.5;
      $$
```

**Deployment:** Direct SQL execution by CI/CD role with audit log entry to `DB_CORTEX.ADMIN.CORTEX_DEPLOYMENT_LOG`.  
**Removal:** Automatic drop based on old/new snapshot comparison.

---

### ⚙️ Procedure

Deploys a stored procedure for data operations.

```yaml
mcp_server_name: MCP_SERVER_ICT_MAIN
schema: ICT
objects:
  - object_type: PROCEDURE
    object_name: SP_UPDATE_CUSTOMER_STATS
    ddl_sql: |
      CREATE OR REPLACE PROCEDURE DB_CORTEX.ICT.SP_UPDATE_CUSTOMER_STATS(environment VARCHAR)
      RETURNS STRING
      LANGUAGE SQL
      EXECUTE AS CALLER
      AS
      $$
      BEGIN
        UPDATE CUSTOMERS SET LAST_UPDATE = CURRENT_TIMESTAMP()
        WHERE STATUS = 'ACTIVE';
        RETURN 'Customer stats updated successfully';
      END;
      $$
```

**Deployment:** Direct SQL execution by CI/CD role with audit log entry to `DB_CORTEX.ADMIN.CORTEX_DEPLOYMENT_LOG`.  
**Removal:** Automatic drop based on old/new snapshot comparison.

---

### 🗃️ Combined Deployment

You can define multiple object types in a single YAML file:

```yaml
mcp_server_name: MCP_SERVER_ICT_MAIN
schema: ICT
objects:

  - object_type: CORTEX SEARCH SERVICE
    object_name: CS_ICT_MAIN
    is_add_into_mcp_server: true
    ddl_sql: |
      CREATE OR REPLACE CORTEX SEARCH SERVICE DB_CORTEX.ICT.CS_ICT_MAIN
      ON COLUMNS (ID, NAME, EMAIL, PHONE)

  - object_type: AGENT
    object_name: AG_ICT_MAIN
    is_add_into_mcp_server: true
    ddl_sql: |
      CREATE OR REPLACE AGENT DB_CORTEX.ICT.AG_ICT_MAIN
      USER_COMMUNICATION_ON_CHAT = true
      INSTRUCTIONS = 'You are a ICT assistant helping with customer queries.'

  - object_type: FUNCTION
    object_name: FN_CUSTOMER_SCORE
    ddl_sql: |
      CREATE OR REPLACE FUNCTION DB_CORTEX.ICT.FN_CUSTOMER_SCORE(amount NUMBER, visits NUMBER)
      RETURNS NUMBER
      LANGUAGE JAVASCRIPT
      STRICT
      AS $$
      return (amount * 0.7) + (visits * 0.3);
      $$

  - object_type: PROCEDURE
    object_name: SP_SYNC_CUSTOMER_DATA
    ddl_sql: |
      CREATE OR REPLACE PROCEDURE DB_CORTEX.ICT.SP_SYNC_CUSTOMER_DATA()
      RETURNS STRING
      LANGUAGE SQL
      EXECUTE AS CALLER
      AS
      $$
      BEGIN
        UPDATE CUSTOMERS SET LAST_SYNC = CURRENT_TIMESTAMP() WHERE STATUS = 'ACTIVE';
        RETURN 'Sync completed successfully';
      END;
      $$
```

---

## 🔄 CI/CD Pipeline

### How It Works

The deployment uses the `deploy_cortex_objects` task from the **dbt-fmk** CLI. It compares two folder snapshots (old vs. new) using file content hashes to deploy only what changed.

```mermaid
flowchart LR
    A[Old Snapshot] --> C{Delta Detection}
    B[New Snapshot] --> C
    C -->|Changed YAML| D[Select all objects in file]
    C -->|Changed SV file| E[Select corresponding Semantic View]
    C -->|Removed object| F[Drop object]
    C -->|No change| G[Skip]
    D --> H[Deploy to Snowflake]
    E --> H
    F --> H
```

### Delta Detection Rules

| Change Detected | Action |
|----------------|--------|
| YAML config file changed | All objects in that file are selected for deployment |
| Semantic view file changed in `folder_path` | Only the corresponding semantic view is deployed |
| Object removed from YAML file | Drop triggered for that object |
| YAML file entirely deleted | All objects previously declared are dropped |
| `is_deploy_to_stage: false` on stage | All declared objects in the file are dropped (semantic views excepted) |
| No relevant changes | File is skipped |

---

## ✅ Validation Rules

The framework enforces the following rules during CI and CD:

- Top-level YAML must be a mapping
- `objects` must be present and non-empty
- Every object must declare a valid `object_type`
- Every object must have a valid `schema` (directly or inherited)
- Non-semantic objects must have `object_name` and `ddl_sql`
- Semantic views must have `folder_path`
- `schema` must be the schema name only — no database qualifier
- `object_name` must use its per-type prefix (`AG_`, `CS_`, `FN_`, `SP_`)
- `ddl_sql` must create the object with a canonical `DB_CORTEX.<SCHEMA>.<NAME>` fully qualified name (an already-suffixed database is rejected)
- `mcp_server_name` is required when any object sets `is_add_into_mcp_server: true`
- `mcp_server_name` must follow `MCP_SERVER_<domain>_<project>` — do **not** add the `_STG`/`_PRD` suffix (the framework appends it; an existing suffix is normalised to the current environment)
- `is_deploy_to_prod` (default `false`) and `is_deploy_to_stage` (default `true`) gate the whole file by target. On **prod** a disabled file is skipped entirely (no deploy, no removed-object drop) — prod is opt-in. On **stage** an explicit `is_deploy_to_stage: false` **drops** every declared object in the file (semantic views excepted), so disabling stage deployment removes what was previously deployed

---

## 🛡️ Schema & Environment Resolution

| Concept | Details |
|---------|---------|
| **Database** | Always `DB_CORTEX` in the YAML — the framework rewrites it with the correct env suffix (`_S`/`_STAGE`/`_LAB`) on every `<DB>.<SCHEMA>.<NAME>` reference, including inner references like an agent's `semantic_view` |
| **Schema** | Resolved from: object-level `schema` → top-level `schema` → `ELT_FRAMEWORK_DOMAIN_NAME` env var |
| **Agent object name** | On the **stage** target only, the framework appends `_STAGE` to an `AGENT` object name (e.g. `AG_SIRIUS` → `AG_SIRIUS_STAGE`). Use the unsuffixed name in the YAML; the deployed object, MCP tool and Snowflake Intelligence registration all use the suffixed name. Other object types and other targets keep their name |

---

## 🤖 Agent rules

For `AGENT` objects, the embedded `CREATE OR REPLACE AGENT … FROM SPECIFICATION '…'` is validated in CI:

- the `FROM SPECIFICATION` block must be delimited by a single quote `'` (not `$$` or `"`) and must contain no `'` inside;
- the agent name must use the `AG_` prefix and a full `DB_CORTEX.<SCHEMA>.<NAME>` relation, **without** an env suffix — on the stage target the framework appends `_STAGE` to the agent name automatically (e.g. `AG_SIRIUS` → `AG_SIRIUS_STAGE`), so stage agents do not collide with prod in the account-level Snowflake Intelligence namespace;
- the agent's schema must match the top-level `schema` (tools may come from other schemas);
- tool names follow their `tool_spec.type`: `cortex_analyst_text_to_sql` → `SV_<NAME>_TOOL`, `cortex_search` → `CS_<NAME>_TOOL`;
- each `tool_spec.name` must have a matching `tool_resources` entry (and vice-versa) — **except** the built-in `sql_exec` tool (see below), which takes no `tool_resources`;
- every `tool_resources` identifier (e.g. `semantic_view`, `cortex_search_service`) must be a full `DB_CORTEX.<SCHEMA>.<NAME>` relation.

!!! tip "Agent MCP tool description comes from the DDL `COMMENT`"
    When an `AGENT` is registered on the MCP server, the registered tool's `description` is taken from the agent DDL's `COMMENT '…'` clause when present (falling back to the object's `description` key, then a generated default). The `COMMENT` is read only from the DDL head — before `FROM SPECIFICATION` — so a `comment:` key inside the embedded specification YAML is never mistaken for it.

    ```sql
    CREATE OR REPLACE AGENT DB_CORTEX.CRM.AG_CRM_MAIN
      COMMENT = 'Answers CRM questions about accounts and opportunities'
    FROM SPECIFICATION '…'
    ```

#### Built-in `sql_exec` tool

`sql_exec` is a Snowflake built-in agent tool that lets the agent execute SQL directly against the warehouse. It is mainly used to run `SHOW` / `DESCRIBE` commands to discover and inspect existing Snowflake objects (databases, schemas, tables, views, semantic views, agents, warehouses, etc.) and their metadata, and to execute SQL produced by a `cortex_analyst_text_to_sql` tool to return the actual rows. It differs from the analyst/search tools:

- both `tool_spec.type` and `tool_spec.name` are the literal value `sql_exec` — it does **not** follow the `SV_`/`CS_` naming convention;
- it has **no** `tool_resources` entry.

```yaml
tools:
  - tool_spec:
      type: sql_exec
      name: sql_exec
      description: >-
        Executes SQL statements against the warehouse — primarily SHOW/DESCRIBE
        to inspect existing Snowflake objects, and analyst-generated SQL to
        return rows.
```

### Snowflake Intelligence

Two AGENT-only options control Snowflake Intelligence registration:

| Field | Default | Description |
|---|---|---|
| `is_add_into_snowflake_intelligence` | `false` | When true, register the deployed agent into a Snowflake Intelligence object |
| `snowflake_intelligence_object_name` | `SNOWFLAKE_INTELLIGENCE_OBJECT_DEFAULT` | Target Snowflake Intelligence object |

When enabled, the framework runs:

```sql
ALTER SNOWFLAKE INTELLIGENCE IF EXISTS IDENTIFIER('<snowflake_intelligence_object_name>')
  ADD AGENT IDENTIFIER('<resolved DB_CORTEX_x.SCHEMA.AG_NAME>');
-- e.g. on stage: ADD AGENT IDENTIFIER('DB_CORTEX_S.QLT.AG_SIRIUS_STAGE')
```

---

## 🧪 IDE Validation

Add a JSON Schema mapping in `.vscode/settings.json` to get real-time YAML validation and autocomplete:

```json
{
  "yaml.schemas": {
    ".github/json_schema/cortex_objects_schema.json": ["**/*.yml"]
  }
}
```

---

