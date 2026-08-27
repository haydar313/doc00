
# 🗃️ SQL Database — Source Configuration Guide

This document explains how to configure data extraction from SQL databases using the EL Framework.

> 💡 For **on-premise database** connection considerations, refer to the [On-Premise Guide](./on_prem_database.md).

---

## 🔐 Credentials

Define connection details under `sql_database.credentials`:

| Field         | Required | Description |
|---------------|----------|-------------|
| `drivername`  | ✅       | SQLAlchemy dialect (e.g., `oracle+oracledb`, `postgresql+pg8000`) |
| `username`    | ✅       | DB username |
| `password`    | ✅       | DB password |
| `database`    | ✅       | DB name (can be empty for some drivername, for Oracle, it is SID) |
| `host`        | ✅       | Hostname or IP address |
| `port`        | ✅       | Port number (e.g., `1521`) |
| `query`       | ❌       | Extra connection options (e.g., Oracle `{"service_name": "BRCEX_PP2"}`) |

> 🔑 **Databricks** authenticates with a **service principal** rather than `username`/`password`: provide `client_id` and `client_secret` instead. See the [Databricks](#databricks) example below.

### 🔁 `credentials_list` (for failover)
If you have multiple hosts and only one is live, define:
```yaml title="el/sql_database.yml"
credentials: {}
credentials_list:
  - {...}
  - {...}
```

---

## 📑 Resource: `sql_tables`

Define multiple tables under `sql_database.sql_tables`:

| Field              | Required | Description |
|--------------------|----------|-------------|
| `name`             | ❌       | Unique resource name. Default: same as `table_name`. Allows multiple resources with the same `table_name` |
| `table_name`       | ✅       | Table name |
| `schema_name`      | ✅       | Schema name |
| `is_incremental`   | ❌       | Extract incrementally? Defaults to `false` |
| `cursor_field`     | ⚠️ If incremental | Field used as the cursor |
| `initial_value`    | ❌ | Start of cursor range (required for `el init`) |
| `end_value`        | ❌ | End of cursor range (only required for `el init`) |
| `chunk_size`       | ❌       | Rows per chunk (default: `10_000`) |
| `partition_criteria` | ❌     | Column for partition filtering |
| `partition_value`  | ❌       | Value of `partition_criteria` |
| `comparison_operator` | ❌   | Default: `==`, options: `<`, `>`, `in`, etc. |
| `lag`              | ❌       | Lookback window for cursor, [learn more](https://dlthub.com/docs/devel/general-usage/incremental-loading#lag--attribution-window) |
| `query`            | ❌       | Custom SQL query (overrides schema/table fields), works with cursor_field incremental |
| `el_partition_query` | ❌       | Custom SQL query for partitioned extraction, required for `el_partition`, must include `distinct` |
| `added_columns`    | ❌       | Required if custom query introduces new columns |
| `backend`    | ❌       | Backend choice (`sqlalchemy`, `pyarrow`, `pandas`), Default to `pyarrow` |
| `kwargs` | ❌       | Additional kwargs, like `included_columns`, [`reflection_level`](https://dlthub.com/docs/dlt-ecosystem/verified-sources/sql_database/advanced) |
| `skip_table_reflection` | ❌       | Boolean flag. When enabled, DLT skips table reflection and does not auto-detect primary keys or column data types. Default is `False`. Works with incremental: the `cursor_field` column is auto-injected (its type inferred from `initial_value`), so declare the cursor in `added_columns` if you need an exact type. |
| `decode_hex_columns` | ❌       | List of column names containing HEX-encoded data to be decoded |
| `decode_hex_encoding` | ❌       | Encoding to use when decoding HEX columns (e.g., 'ibm-939', 'ibm-935'). This can be set to a `list` as well. Requires PyICU library and backend='pandas' |

> 🧠 If `query` is used, `table_name`, `schema_name`, and partition configs are ignored.

---

### ⏱️ Incremental Extraction

Set `is_incremental: true` and define a `cursor_field`. The last extracted value is stored in a `_dlt_pipeline_state` file.

📍 You can manually clear this state during development by deleting the folder at:
```
<destination_path>/_dlt_pipeline_state/
```

📤 Know more about [**Pipeline state**](../pipeline_state.md)

---
Here’s a polished version of your **Partitioned extraction** section — rewritten for clarity, flow, and consistency, while keeping your original examples intact:

---

## 🧩 Partitioned Extraction

Partitioned extraction allows you to extract subsets of data from a SQL database table by filtering on a specific column (the partition key).

To enable partitioned extraction, provide the following parameters in your table config:

- **`partition_criteria`**: the column to filter on (e.g., a business unit or environment).
- **`partition_value`**: the value to match against `partition_criteria`.

This setup extracts only the rows where the `partition_criteria` equals the `partition_value`.

### ✅ Example: Static Partition Value

```yaml hl_lines="17 18" title="el/sql_database_partitioned.yml"
auto_compile_prod_from_stage_target: True
stage:
  sources:
    sql_database:
      credentials:
        drivername: "postgresql+pg8000"
        database: "lakehouse_repository"
        username: el_user
        password: "{{EL-ICT-STG--EL-FRAMEWORK-TEST-POSTGRES-PASSWORD}}"
        host: lakehousepg-stage.postgres.database.azure.com
        port: 5432

      sql_tables:
        - table_name: mdt_pipeline_dependency
          schema_name: dg_metadata
          is_incremental: False
          partition_criteria: gn_owner_account
          partition_value: el_developer
          chunk_size: 1_000
          # Will extract only rows where gn_owner_account = 'el_developer'
 
  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_framework_test
      business_domain_code: ict
```

---

### 🔁 Dynamic Partitioning with partition_id

Instead of hardcoding `partition_value`, you can pass it at runtime using the `partition_id` parameter in the DAG task config. 
This is useful when running the same config across different values of a partition column, such as multiple teams or regions — without duplicating the YAML.

---

#### 📄 `partition_id_test.yml`

```yaml hl_lines="17 18" title="el/sql_database_partition_id.yml"
auto_compile_prod_from_stage_target: True
stage:
  sources:
    sql_database:
      credentials:
        drivername: "postgresql+pg8000"
        database: "lakehouse_repository"
        username: el_user
        password: "{{EL-ICT-STG--EL-FRAMEWORK-TEST-POSTGRES-PASSWORD}}"
        host: lakehousepg-stage.postgres.database.azure.com
        port: 5432

      sql_tables:
        - table_name: mdt_pipeline_dependency
          schema_name: dg_metadata
          is_incremental: False
          partition_criteria: gn_owner_account
          partition_value: <partition_id>
          chunk_size: 1_000

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_framework_test
      business_domain_code: ict
```

---

#### ⚙️ `dags.yml`

```yaml hl_lines="7" title="airflow/dags.yml"
# ...
- dag_name: el_run_postgres_diff_configs
  cron: 0 15 * * 0
  tasks: 
    - task_name: postgres_test_partition_id
      command_type: el run
      partition_id: qlik_migration_developer
      config_yml_path: el/postgres_test_partition_id.yml
      source_type: sql_database
      resource_name: sql_tables
```

> 🔁 With this setup, you can reuse the same YAML and schedule multiple DAG tasks with different `partition_id` values.

---

Let me know if you'd like collapsible tabs between the examples or a diagram to visualize the flow!

## Example configs

### Oracle (version 12+)

Below is an example of a configuration file for extracting data from an Oracle database:

```yaml title="el/sql_database_oracle_12_plus.yml"
auto_compile_prod_from_stage_target: true
stage:
  sources:
    sql_database:
      credentials:
        drivername: "oracle+oracledb"
        username: BRC_SD41847
        database: "" #IF SID: put as Database name
        password: "{{EL-MFG-STG--TEST-BRC-SD41847-PWD}}"
        host: pyox2k01.inetpsa.com
        port: 1521
        query: {"service_name": "BRCEX_PP2"}

      sql_tables:
        - table_name: qmng022_clms_warr
          schema_name: BRC07
          is_incremental: True
          cursor_field: dc_date_maj
          initial_value: 2023-01-01
          chunk_size: 10_000

        - table_name: qmng014_ear
          schema_name: BRC07
          is_incremental: True
          cursor_field: date_creation
          initial_value: 2010-01-01
          end_value: 2020-01-01
          chunk_size: 10_000

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
      schema_contract: add_new_column
```

### Oracle (version ≤ 11.2)

!!! TIP "Oracle Local run"
    For older Oracle DB version less or equal than 11.2 we have to use another driver (thick mode),
    follow [Oracle DB (≤ 11.2)](../el_local_troubleshooting.md#oracle-db-112) for more informations.

```yaml title="el/sql_database_oracle_11_2.yml"
auto_compile_prod_from_stage_target: true
stage:
  sources:
    sql_database:
      credentials:
        drivername: "oracle+cx_oracle"
        username: BRC_SD41847
        database: ""
        password: "{{EL-MFG-STG--TEST-BRC-SD41847-PWD}}"
        host: pyox2k01.inetpsa.com
        port: 1521
        query: {"service_name": "BRCEX_PP2"}

      sql_tables:
        - table_name: qmng022_clms_warr
          schema_name: BRC07
          is_incremental: True
          cursor_field: dc_date_maj
          initial_value: 2023-01-01
          chunk_size: 10_000

        - table_name: qmng014_ear
          schema_name: BRC07
          is_incremental: True
          cursor_field: date_creation
          initial_value: 2010-01-01
          end_value: 2020-01-01
          chunk_size: 10_000

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
      schema_contract: add_new_column
```

### Microsoft SQL Server

```yaml title="el/sql_database_mssql.yml"
auto_compile_prod_from_stage_target: true
stage:
  sources:
    sql_database:
      credentials:
        drivername: "mssql+pymssql"
        database: el-fmk-poc
        username: "{{EL-MFG-STG--TEST-USERNAME}}"
        password: "{{EL-MFG-STG--TEST-PASSWORD}}"
        host: el-fmk-poc.database.windows.net
        port: 1433

      sql_tables:
        - table_name: unsw_flow1
          schema_name: dbo
          is_incremental: False
          query: "select *, 1 as add_int from dbo.unsw_flow1"
          added_columns:
            - {"name": add_int, "data_type": "int"}

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
      schema_contract: add_new_column
```

### Microsoft Fabric Lakehouse (SQL analytics endpoint)

You can extract from a **Microsoft Fabric Lakehouse** (or Warehouse) through its **SQL analytics endpoint**, which behaves like Azure SQL / SQL Server. No new source or framework change is required — use the standard `sql_database` source with the `mssql+pyodbc` driver and the pre-installed **ODBC Driver 18 for SQL Server**.

!!! warning "Fabric requires Microsoft Entra (Azure AD) authentication"
    The Fabric SQL endpoint does **not** support SQL username/password login. You must authenticate with Microsoft Entra ID (service principal or managed identity) and connection encryption is mandatory (`Encrypt=yes`). These options are passed through the `query` block, which is appended to the ODBC connection string.

**Service principal authentication:**

```yaml title="el/sql_database_fabric.yml"
auto_compile_prod_from_stage_target: true
stage:
  sources:
    sql_database:
      credentials:
        drivername: "mssql+pyodbc"
        # SQL analytics endpoint of the workspace
        host: "<workspace>.datawarehouse.fabric.microsoft.com"
        # The Lakehouse / SQL endpoint name
        database: "<lakehouse_sql_endpoint>"
        # Service principal: UID = app (client) id, PWD = client secret
        username: "{{EL-XXX-STG--FABRIC-SP-CLIENT-ID}}"
        password: "{{EL-XXX-STG--FABRIC-SP-CLIENT-SECRET}}"
        port: 1433
        query:
          driver: "ODBC Driver 18 for SQL Server"
          Authentication: "ActiveDirectoryServicePrincipal"
          Encrypt: "yes"

      sql_tables:
        - table_name: my_delta_table
          schema_name: dbo
          is_incremental: False

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
      schema_contract: add_new_column
```

!!! tip "Managed identity"
    When running on an Azure resource with a managed identity, drop `username`/`password` and set `Authentication: "ActiveDirectoryMsi"` in the `query` block instead.

**Notes & limitations:**

- The Fabric SQL analytics endpoint is **read-only** — it is intended for extraction only.
- Tables in the Lakehouse are exposed under the `dbo` schema by default.
- Standard T-SQL metadata is available, so table reflection works. If reflection ever misbehaves, set `skip_table_reflection: true` together with an explicit `query`.
- The service principal (or managed identity) must be granted read access to the Fabric workspace/lakehouse.

### Big query

```yaml title="el/sql_database_bigquery.yml"
auto_compile_prod_from_stage_target: true
stage:
  sources:
    sql_database:
      credentials:
        drivername: "bigquery"
        username: ""
        database: ""
        password: ""
        host: "psa-dna-netbooster"
        query:
          credentials_base64: "{{EL-MFG-STG--TEST-GCP-B64}}"

      sql_tables:
        - table_name: ga_sessions_20170521
          schema_name: "100123981"
          is_incremental: False
          chunk_size: 10_000
          lag: 10
          kwargs:
            included_columns: 
              - "VisitId"
              - "hits"
              - "visitorId"
              - "visitNumber"
              - "visitStartTime"
              - "date"
              - "totals" 
              - "trafficSource"
              - "device"
              - "geoNetwork"
              - "customDimensions"
              - "fullVisitorId"
              - "userId"
              - "channelGrouping"
              - "socialEngagementType"

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
      schema_contract: add_new_column
```

To authenticate with BigQuery, you can use the `query.credentials_base64` field to pass the base64 encoded credentials string. 
You can generate the credentials string using the following scirpt:

```python
from pathlib import Path

from el_fmk.local_mode.helpers import b64_encode_json_file


credentials_file_path = Path("path/to/credentials.json")
b64_encoded_credentials = b64_encode_json_file(credentials_file_path)

print(b64_encoded_credentials)

```

### DB2

!!! TIP "IBM DB2 Local run"
    In local mode DB2 requires some libraries, follow [IBM DB2](../el_local_troubleshooting.md#ibm-db2) for more informations.

!!! TIP "DB2 license"
    When running a DB2 extraction job in Airflow, you may encounter a “missing license” error. In such cases, use the dedicated DB2 image, identified by the -db2 suffix. For example, if your current el_fmk_version is 0.7.7, the corresponding DB2 image will be 0.7.7-db2. You can also specify a dedicated el_fmk_version for a particular DAG.

db2 example configuration:

```yaml title="el/sql_database_db2.yml"
auto_compile_prod_from_stage_target: true
stage:
  sources:
    sql_database:
      credentials:
        drivername: "db2+ibm_db"
        database: DW005
        username: "{{EL-MFG-STG--TEST-USERNAME}}"
        password: "{{EL-MFG-STG--TEST-PASSWORD}}"
        host: shi004edwp01.shdc.chrysler.com
        port: 11220

      sql_tables:
        - table_name: DEALERADDRESS
          schema_name: W
          is_incremental: False

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
      schema_contract: add_new_column
```

db2 example configuration with HEX decoding:

```yaml title="el/sql_database_db2_hex_decode.yml"
auto_compile_prod_from_stage_target: True
stage:
  sources:
    sql_database:
      credentials:
        drivername: "db2+ibm_db"
        username: "{{EL-MFG-STG--TEST-USERNAME}}"
        password: "{{EL-MFG-STG--TEST-PASSWORD}}"
        database: LOCFBA
        host: BE18DNS5.inetpsa.com
        port: 446
 
      sql_tables:
        - table_name: SAGQVCO7
          name: SAGQVCO7_CN  # can have different resource names but keep same table_name, must use with dbt-fmk 0.6.1+
          schema_name: SAMBA00S
          is_incremental: False
          backend: pandas
          query: |-
            select co_dossier, cl_codpays, HEX(co_comm) as co_comm_hex from samba00S.sagqvco7
            join samba00S.sagqvin7 on in_dossier = co_dossier
            join samba00S.saaqvcl7 on cl_client = in_cre and cl_codpays = 'CN' with ur

          decode_hex_columns: ["co_comm_hex"]
          decode_hex_encoding: "ibm-935"  # can be a list as well, e.g: ["ibm-935", "ibm-935", ...]
          skip_table_reflection: True

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ep
      application_data_source_code: exadata
      business_domain_code: mfg
      schema_contract: add_new_column
```

### PostgreSQL

```yaml title="el/sql_database_postgresql.yml"
auto_compile_prod_from_stage_target: true
stage:
  sources:
    sql_database:
      credentials:
        drivername: "postgresql+pg8000"
        database: "lakehouse_repository"
        username: el_user
        password: "{{EL-MFG-STG--TEST-ELUSER}}"
        host: lakehousepg-stage.postgres.database.azure.com
        port: 5432

      sql_tables:
        - table_name: mdt_table_tag_mapping
          schema_name: dg_metadata
          is_incremental: False
          chunk_size: 1_000
          query: "select gn_object_key, id_tag_id, 1 as add_int from dg_metadata.mdt_table_tag_mapping"
          kwargs:
            included_columns:
              - "gn_object_key"
              - "id_tag_id"
 
  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
      schema_contract: add_new_column
```

### PostgreSQL credentials_list

```yaml title="el/sql_database_postgresql_credentials_list.yml"
auto_compile_prod_from_stage_target: False
stage:
  sources:
    sql_database:
      credentials: {}
      credentials_list:
        - drivername: "postgresql+pg8000"
          database: "lakehouse_repository"
          username: el_user
          password: "{{EL-MFG-STG--TEST-ELUSER}}"
          host: lakehousepg-stage.postgres.database.azure.com
          port: 5431
        - drivername: "postgresql+pg8000"
          database: "lakehouse_repository"
          username: el_user
          password: "{{EL-MFG-STG--TEST-ELUSER}}"
          host: lakehousepg-stage.postgres.database.azure.com
          port: 5432


      sql_tables:
        - table_name: mdt_table_tag_mapping
          schema_name: dg_metadata
          is_incremental: False
          chunk_size: 1_000
 
  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: mfg
```
### Sybase

```yaml title="el/sql_database_sybase.yml"
auto_compile_prod_from_stage_target: True
stage:
  sources:
    sql_database:
      credentials:
        drivername: "sybase+pyodbc"
        database: CATS_CORPORATE_SCORECARD
        username: clteaa
        password: "{{ EL-RNA-STG--DATASCI-INGESTION-3 }}"
        host: srvr0687.dbms.chrysler.com
        port: 10687
        query: {"driver": "Sybase"}

      sql_tables:
      - table_name: DL_CATS_ABS_DATA
        schema_name: dbo
        chunk_size: 10_000
        is_incremental: False
        cursor_field:
        initial_value: 1
        end_value:
        backend: sqlalchemy

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}_{YYYY}{MM}{DD}{HH}{mm}{ss}"
      bucket_url: "{{ DLT_BUCKET_URL }}"
      region_code: na
      application_data_source_code: abs
      business_domain_code: human_resources
      confidentiality_tag:
      schema_contract: sync_all_columns
```

### MySQL

```yaml title="el/sql_database_mysql.yml"
auto_compile_prod_from_stage_target: False
stage:
  sources:
    sql_database:
      credentials:
        drivername: "mysql+pymysql"
        database: ""
        username: MySQLAdminStage
        password: "{{EL-ICT-STG--EL-FRAMEWORK-TEST-MYSQL-PASSWORD}}"
        host: "lakehousemysql-test.mysql.database.azure.com"
        port: 3306
        query: 
          ssl_ca: ""
          ssl_verify_cert: false
      sql_tables:
        - table_name: Test_Table
          schema_name: db_test
          is_incremental: False
          chunk_size: 1000
          skip_table_reflection: True
 
  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}_{YYYY}{MM}{DD}{HH}{mm}{ss}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_framework_test
      business_domain_code: ict
```

!!! Note "SSL protocol"
    This connection to the mySQL database require SSL protocol and disabling verify server certificate. All these connection parameters can be set with the <query> parameter

### Databricks

Extract from a **Databricks SQL warehouse** (the SQL analytics endpoint) using the `databricks` drivername.

Databricks does not accept a username/password: it authenticates with a **service principal** (an Entra ID / Databricks app identity) via the OAuth machine-to-machine flow. You provide `client_id` and `client_secret`, and the framework fetches and refreshes the access token for you — there is no personal access token to rotate. Only the service principal secret itself expires, so ask your infra team when it does and plan to rotate it in the Secret landing zone before then.

The `host` and `http_path` fields describe the warehouse, while `catalog` and `schema` (passed under `query`) point at the data:

!!! TIP "Where to find these values"
    - **`host`** and **`http_path`**: in the workspace open **SQL → SQL Warehouses → your warehouse → Connection details**. *Server hostname* → `host` (e.g. `adb-....azuredatabricks.net`, no `https://`), *HTTP path* → `http_path`.
    - **`catalog`** and **`schema`**: the first two levels of your table's `catalog.schema.table` name — browse them in **Catalog Explorer**.

    Make sure the service principal has permission to use the SQL warehouse and to read the target catalog/schema/tables.

```yaml title="el/sql_database_databricks.yml"
auto_compile_prod_from_stage_target: true
stage:
  sources:
    sql_database:
      credentials:
        drivername: "databricks"
        client_id: "{{EL-MFG-STG--TEST-DATABRICKS-CLIENT-ID}}"
        client_secret: "{{EL-MFG-STG--TEST-DATABRICKS-CLIENT-SECRET}}"
        database: ""
        host: "adb-1234567890123456.7.azuredatabricks.net"
        port: 443
        query:
          http_path: "/sql/1.0/warehouses/abc123def456"
          catalog: "my_catalog"
          schema: "my_schema"

      sql_tables:
        - table_name: my_table
          schema_name: my_schema
          is_incremental: False
          chunk_size: 10_000

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
      schema_contract: add_new_column
```

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../../elt_introduction.md).
- [EL Introduction](../introduction.md) — how Extract-and-Load works
- [Config YML file explained](../yaml_config_file_explained.md) — how every source is configured
- [Schema and data contracts](../schema_contract.md) — control schema drift
- [Pipeline state](../pipeline_state.md) — how incremental extraction works
