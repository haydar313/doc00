# ❄️ Streamlit Apps on Snowflake

## 📖 Overview

Streamlit apps are deployed directly to **Snowflake Streamlit** via the dbt-fmk framework. Each app lives in its own folder with a `pyproject.toml` that defines the app metadata, dependencies, and Snowflake-specific settings. The framework handles CI validation and CD deployment through a single entry point.

!!! info "Framework-Managed Deployment"
    The dbt-fmk framework automatically manages app deployment. Developers don't need to run SQL queries like `CREATE OR REPLACE STREAMLIT ...` — everything is handled through the CI/CD pipeline.


---

## 📁 Repository Structure

A Streamlit apps repository follows this layout:

```
<domain_name>-streamlit-apps/
├── cicd.yml                          # Framework version
└── apps/
    └── snowflake/
        └── <app_name>/              # Folder name MUST match [project].name
            ├── pyproject.toml       # App configuration (required)
            ├── streamlit_app.py     # Main entry point
            ├── snowflake_objects.yml # Snowflake table definitions (optional)
            └── ...                  # Other app files
```

---

## 🏷️ Naming Conventions

### 🔤 Project Code

Each domain team has a **project code** (e.g., `fmkb`). This code is the root of all naming and is defined in `[tool.fmk].project_code` of `pyproject.toml`.

!!! note "Project Code Requirements"
    - Must be a **4-letter acronym** of your project
    - One project can have **several apps**

### 📛 App Name

| Rule | Example |
|---|---|
| Must start with `project_code` | `fmkb_remy` |
| Defined in `[project].name` | `name = "fmkb_remy"` |
| Folder name must match app name exactly | Folder: `fmkb_remy/` |

### 🗄️ Snowflake Table Names

You can define a list of tables in `snowflake_objects.yml` that your app will use. Each table name must start with the **app name** to ensure uniqueness and clarity in Snowflake:

| App Name      | Valid Table Name         | Invalid Table Name   |
|---------------|--------------------------|----------------------|
| `fmkb_remy`   | `FMKB_REMY_WRITE_TABLE`  | `MY_CUSTOM_TABLE`    |

### 🏗️ Snowflake Database & Schema

The app is deployed into `DB_STREAMLIT` with a target-based suffix:

| Target | Database | Example Stage Path |
|---|---|---|
| `prod` | `DB_STREAMLIT` | `@DB_STREAMLIT.ICT.APP_STAGES/fmkb_remy/` |
| `stage` | `DB_STREAMLIT_S` | `@DB_STREAMLIT_S.ICT.APP_STAGES/fmkb_remy/` |

The schema is the **domain code** (e.g., `ict`, `fin`, `scm`).

!!! tip "Table Location"
    Tables created for the app are located in the same database and business domain schema where the app is deployed.

---

## ⚙️ Configuration: `pyproject.toml`

### 📝 Full Example

```toml
[project]
name = "fmkb_remy"
version = "1.0.0"
description = "DQ Rule proposer"
requires-python = ">=3.11"
dependencies = [
    "snowflake-snowpark-python",
    "streamlit==1.52.2",
]

[tool.fmk]
main_file = "streamlit_app.py"
is_deploy_to_prod = false
is_deploy_to_stage = true
project_code = "fmkb"
runtime = "container"
title = "Remy — Data Quality Rule Recommender"
domain_name = "AFS" # for regional snowflake only

```

### 📋 Required Fields

#### `[project]` section

| Field | Description |
|---|---|
| `name` | App name. Must start with `project_code`. Must match the folder name. |
| `description` | Human-readable description of the app. |
| `requires-python` | Minimum Python version (e.g., `">=3.11"`). |
| `dependencies` | List of pip dependencies the app needs at runtime. |

#### `[tool.fmk]` section

| Field | Default | Description |
|---|---|---|
| `project_code` | *(required)* | Prefix for all naming (app name, table names). Must be a **4-letter acronym** of your project. |
| `main_file` | `streamlit_app.py` | The Python file Snowflake launches as the app entry point. |
| `is_deploy_to_stage` | `true` | Set to `false` to skip stage deployment. If the app already exists in Snowflake stage, it will be automatically dropped by the cleanup pipeline. |
| `is_deploy_to_prod` | `false` | Set to `true` to enable production deployment. |
| `runtime` | `container` | Execution environment for the app. Valid values: `container`, `warehouse`. |
| `title` | *(optional)* | Human-readable display name for the app (e.g., `"Remy — Data Quality Rule Recommender"`). |
| `domain_name` | *(optional)* | Overrides `ELT_FRAMEWORK_DOMAIN_NAME` for domain resolution. Required for `snowflake_na` and other regional platform apps. Ignored on `snowflake_global` and `lakehouse_global`. |

---

## 📦 Optional: `snowflake_objects.yml`

If your app needs to read/write Snowflake tables, define them in `snowflake_objects.yml`. During **CD**, these tables are automatically created (using `CREATE TABLE IF NOT EXISTS`).

### 💡 Example

```yaml
tables:
  - name: FMKB_REMY_WRITE_TABLE
    description: Table storing DQ rule proposer results
    columns:
      - name: cd_data_owner_logical_region_code
        data_type: VARCHAR(2)
        description: Source logical region code
      - name: gn_file_name
        data_type: VARCHAR
        description: Reference file name
      - name: id_row_number_id
        data_type: NUMBER(38,0)
        description: Row identifier
      - name: dt_created
        data_type: TIMESTAMP_NTZ
        description: Creation timestamp
```

### 🔧 Column Definition

Each column requires:

| Field | Required | Description |
|---|---|---|
| `name` | ✅ Yes | Column name. |
| `data_type` | ✅ Yes | A valid Snowflake data type (see below). |
| `description` | ✅ Yes | Column description. |

---

## 🚀 CI/CD Pipeline

### 🔍 CI: Validation Checks

CI runs automatically on pull requests. It validates the app configuration **without** connecting to Snowflake.

Checks performed:

1. ✅ `[project].name` starts with `[tool.fmk].project_code`
2. ✅ Folder name matches `[project].name`
3. ✅ Required fields exist in `[project]`: `name`, `description`, `requires-python`, `dependencies`
4. ✅ If `snowflake_objects.yml` exists:
   - Valid YAML structure
   - Each table has a `name` starting with the app name
   - Each column has a valid `name` and `data_type`

All errors are collected and reported together. Example output on failure:

```
❌ CI checks failed for fmkb_remy with 2 error(s):
  - Required field 'description' missing in [project] section of pyproject.toml
  - project_code must be a 4-letter acronym
```

### 📤 CD: Deployment

CD runs when a tag is created. It performs the following steps in order:

```
1. 📂 Upload all app files  -->  @DB_STREAMLIT_S.{domain}.APP_STAGES/{app_name}/
2. 🚀 Deploy app            -->  CALL DB_STREAMLIT.ADMIN.DEPLOY_APP(...)
3. 🔑 Grant access          -->  CALL DB_STREAMLIT.ADMIN.GRANT_APP_ACCESS(...)
4. 🔗 Log app URL           -->  https://{account}.snowflakecomputing.com/#/streamlit-apps/...
5. 🗄️ Create tables         -->  CREATE TABLE IF NOT EXISTS ... (from snowflake_objects.yml)
```

#### 🔐 Access Roles

Roles granted depend on the platform. The `CMN` domain always uses `CMN_{env}_BL_READER` regardless of platform.

**`snowflake_global` / `lakehouse_global` (default)**

| Target | Roles Granted |
|---|---|
| `stage` | `ZSNF.{domain}ITDEV`, `ZSNF.{domain}ITOPS`, `ZSNF.{domain}DTSANA` |
| `prod` | `ZSNF.{domain}BUUSR`, `ZSNF.{domain}ITOPS`, `ZSNF.{domain}BUDTO`, `ZSNF.{domain}ITDEV`, `ZSNF.{domain}DTSANA` |

**`snowflake_na`**

| Target | Roles Granted |
|---|---|
| `stage` | `ZKNA.DEV{domain}`, `ZKNA.OPS{domain}` |
| `prod` | `ZKNA.DTS{domain}`, `ZKNA.ANA{domain}`, `ZKNA.DEV{domain}`, `ZKNA.PUB{domain}` |

#### 🛡️ Deployment Guards

| Target | Flag | Default | Behaviour when disabled |
|---|---|---|---|
| `stage` | `is_deploy_to_stage` | `true` | CD step is skipped. If the app already exists in Snowflake, it is dropped by the cleanup pipeline. |
| `prod` | `is_deploy_to_prod` | `false` | CD step is skipped. Production deployment must be explicitly opted-in. |

---

### 🧹 App Cleanup

The cleanup pipeline runs on every CD tag and automatically **drops apps from Snowflake** when either:

1. The **app folder was deleted** from the repository, or
2. The **deployment flag was disabled** (`is_deploy_to_stage = false` for stage, `is_deploy_to_prod = false` for prod) while the app still exists in Snowflake.

Only apps that were previously managed by this repository (detected via the latest git tag) are considered — manually created apps or apps owned by other repositories are never touched.

!!! warning "Deleting an app"
    To remove an app from Snowflake, simply delete its folder from the repository and merge. The cleanup pipeline will drop the app automatically on the next CD run.

---

## 🔐 Data Permissions

### Domain-Specific Apps

A Streamlit app deployed within a domain (e.g., `fin`, `scm`, `ict`) has **automatic read access** to all tables belonging to that domain, **excluding** tables classified as **C3** or **PI**.

No additional permission setup is required — the framework grants access based on the domain the app is deployed into.

### Cross-Domain Apps (cmn domain in lhs17)

For apps deployed under the **cmn** (common) domain in `lhs17`, the app uses **caller's rights**. This means the app executes with the permissions of the user using the app, rather than the app owner.

Cross-domain apps must:

- **Use a dedicated warehouse** — Cross-domain apps must use their own dedicated warehouse (`WH_SIS_CMN_STG` for stage, `WH_SIS_CMN_PRD` for production) instead of relying on the default session warehouse.
- **Use `st.connection`** — Establish the Snowflake session via `st.connection("snowflake")` (with caller's rights when available) to properly manage session context.

```python
@st.cache_data(show_spinner=False)
def get_warehouse_from_app_location() -> str:
    """Determine warehouse based on the SiS app's own database location."""
    session = get_active_session()
    app_db = session.sql("SELECT CURRENT_DATABASE() AS db").collect()[0][0]
    is_stage = app_db.upper().endswith("_S")
    warehouse = "WH_SIS_CMN_STG" if is_stage else "WH_SIS_CMN_PRD"  # CURRENT_DATABASE will be DB_STREAMLIT(_S), so we can determine the environment from that and select the correct warehouse
    return warehouse


def get_snowflake_session(warehouse: str, database: str, schema: str):
    try:
        conn = st.connection("snowflake", "snowflake-callers-rights")
    except st.errors.StreamlitAPIException:
        conn = st.connection("snowflake")  # for local development without caller's rights (.streamlit/secrets.toml must have a "snowflake" connection defined)
    session = conn.session()
    session.use_warehouse(warehouse)  # use warehouse from get_warehouse_from_app_location() 
    session.use_database(database)  # the database your queries will run against
    session.use_schema(schema)  # the schema your queries will run against
    ctx = session.sql(
        "SELECT CURRENT_ROLE() AS role, CURRENT_WAREHOUSE() AS warehouse, "
        "CURRENT_DATABASE() AS db, CURRENT_SCHEMA() AS schema"
    ).collect()[0]
    st.toast(
        f"Session context — Role: {ctx['ROLE']}, Warehouse: {ctx['WAREHOUSE']}, "
        f"DB: {ctx['DB']}, Schema: {ctx['SCHEMA']}"
    )   # show what permissions the app is running with (useful for debugging caller's rights)
    return session
```

You can also refer to the example project:
[cmn-streamlit-apps/fmkb_remy](https://github.psa-cloud.com/lhs17/cmn-streamlit-apps/tree/stage/apps/snowflake/fmkb_remy)

!!! note "Caller's Rights Implications"
    With caller's rights, each user sees only the data their own Snowflake role is permitted to access. This is the recommended approach for shared apps that serve multiple domains.

---

## 🕗 Container Runtime Shutdown Schedule

Apps running on the **container runtime** are subject to a daily automatic shutdown at **20:00 CET** to reduce infrastructure costs. This is enforced by a scheduled Snowflake task that suspends the compute pool, terminating all active container-based Streamlit sessions.

!!! warning "Daily Container Shutdown at 20:00 CET"
    All apps using `runtime = "container"` will be **shut down every day at 20:00 CET**. Any in-progress user sessions will be terminated. Users must reopen the app after the shutdown — it will restart automatically on the next request.

---

## ✅ Quick Start Checklist

1. 📂 Create your app folder: `apps/snowflake/{project_code}_{app_identifier}/`
2. 📝 Add `pyproject.toml` with all required fields
3. 🐍 Add `streamlit_app.py` as your entry point
4. 🗄️ (Optional) Add `snowflake_objects.yml` if your app needs tables
5. 🏷️ Ensure all names follow the `{project_code}_*` prefix convention
6. 🔀 Push your branch and open a PR -- CI will validate automatically
7. 🏁 When ready, merge to trigger CD deployment

## 💡 Example APPs

- [**Remy**](https://app.snowflake.com/nu14656/stellantis_azure_eunth_prod/#/streamlit-apps/DB_STREAMLIT.CMN.FMKB_REMY) : This app automatically analyzes your Snowflake table (data profiling, naming conventions) and proposes data quality rules based on actual data patterns.

---
