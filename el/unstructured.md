# 📝 Unstructured Data ingestion with EL Framework

## 🧭 Overview

The EL Framework provides specialized support for ingesting **unstructured data** (files like PDFs, images, videos, documents, etc.) from external systems into the Lakehouse.

There are two main approaches:

- **File copying** — use `filesystem/copy_files` to mirror raw files into the unstructured zone for downstream processing (Databricks, ML workflows).
- **Parse and chunk** — use `unstructured/parse_documents` and `unstructured/chunk_documents` to convert documents into retrieval-ready chunk rows for RAG and enterprise search.

This guide covers the file copying approach and the high-level architecture. See [Unstructured Source](./sources/unstructured.md) for the full parse and chunk documentation.

---

## 🧬 Integration Paths at a Glance

The same EL resources (`copy_files`, `parse_documents`, `chunk_documents`) feed **two downstream integration paths**. They differ only in **where the chunks land** and **what consumes them** — selected by a single `destination_layer` setting on the chunk task. Everything upstream is identical.

| Aspect | 🧱 Databricks Path | ❄️ Snowflake Path |
| ------ | ----------------- | ----------------- |
| `destination_layer` | `unstructured` | `landingzone` |
| Storage | Unstructured zone (ADLS / S3), mounted as a Databricks Volume | Landingzone Parquet → Snowflake table |
| Load step | None — consumed directly via Volume mount | `dbt load` (`COPY INTO`) |
| Retrieval | Databricks AI / ML / GenAI workloads | Cortex Search service (exposed via MCP) |
| Use when | Consumers run in Databricks | Consumers run in Snowflake |

- **🧱 Databricks path** → [Databricks Integration Path](#-databricks-integration-path)
- **❄️ Snowflake path** → [Snowflake Integration Path](#-snowflake-integration-path)

---

## 🧱 Databricks Integration Path

Files land in the **`unstructured` zone** (Azure ADLS / AWS S3), organized by sub-folder. The entire zone is mounted as **Databricks Volumes** for ML and GenAI workloads. This is the default path.

### 🏗️ Architecture

```mermaid
graph LR
    A[External System] -->|"① copy_files"| B
    B -->|"② parse_documents"| C
    C -->|"③ chunk_documents"| D
    B -->|Volume Mount| E
    C -->|Volume Mount| E
    D -->|Volume Mount| E

    B["raw files<br/>/unstructured/.../raw/"]
    C["parsed markdown<br/>/unstructured/.../parsed/"]
    D["chunk files<br/>/unstructured/.../chunks/"]
    E[("Databricks\nAI/ML Workloads")]

    subgraph zone["Unstructured Zone — Azure ADLS / AWS S3"]
        B
        C
        D
    end

    style A fill:#e1f5ff
    style B fill:#fff3cd
    style C fill:#fff3cd
    style D fill:#fff3cd
    style E fill:#f3e5f5
    style zone fill:#fffde7,stroke:#f9a825
```

| Step | EL resource | What it does |
| ---- | ----------- | ------------ |
| ① | `filesystem/copy_files` | Mirrors raw files into the unstructured zone |
| ② | `unstructured/parse_documents` | Converts raw files to structured markdown, stored in the same zone |
| ③ | `unstructured/chunk_documents` | Splits markdown into chunk files, stored in the same zone |

All outputs land in the **same unstructured zone** and are mounted as **Databricks Volumes**.

> Steps ② and ③ are optional. Use only `copy_files` when downstream processing happens entirely in Databricks. Add `parse_documents` and `chunk_documents` when you need chunk files for RAG and enterprise search.

See [Unstructured Source](./sources/unstructured.md) for configuration details on `parse_documents` and `chunk_documents`.

---

### 📝 Examples of `copy_files`

See more `copy_files` options in the [Filesystem Source Guide](./sources/filesystem.md#-copy_files).

=== "el/s3_unstructured.yml"
    ```yaml title="el/s3_unstructured.yml" hl_lines="20"
    auto_compile_prod_from_stage_target: True
    stage:
      sources:
        filesystem:
          credentials:

          copy_files:
            - table_name: B4U0027804
              bucket_url: "s3://testdltdata/datapath/"
              file_pattern: "B4U0027804.*.csv"
              is_file_incremental: False

      destination:
        filesystem:
          layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
          bucket_url: "{{DLT_BUCKET_URL}}" 
          region_code: ee
          application_data_source_code: el_test
          business_domain_code: ict
          destination_layer: unstructured
    ```

=== "airflow/dags.yml"
    ```yaml title="airflow/dags.yml" hl_lines="2"
    cloud: azure
    platform: lakehouse_global

    framework_version: 0.6.1
    image_version: 1.8.1c
    stla_utils_version: 0.5.0
    el_fmk_version: 0.7.8

    domain_name: ict
    project_name: framework_test

    if_auto_dag_generation: True

    dags:
      - dag_name: unstructured
        triggers:
          - trigger_type: upstream_dags
            trigger_name: starter_dag
            trigger_params:
              dag_ids: [dbt_ict_el_framework_test--starter_dag]

        tasks:
          - task_name: s3_copy_unstructured
            command_type: el run
            config_yml_path: el/s3_copy_unstructured.yml
            source_type: filesystem
            resource_name: copy_files
            custom_env_vars:
              DLT_PROJECT_AWS_ROLE_ARN: ...
              DLT_PROJECT_AWS_EXTERNAL_ID: ...

          - task_name: databricks_workflow_unstructured
            command_type: databricks run
            databricks_job_name: ...
            task_depends_on: previous
    ```

---

## ❄️ Snowflake Integration Path

The architecture above lands chunk files in the `unstructured` zone for **Databricks** consumption. For teams on **Snowflake**, the same parse-and-chunk EL resources feed a different destination: the **landingzone**, where `dbt load` ingests the chunks into a Snowflake table that a **Cortex Search** service indexes for retrieval.

The only EL change is the destination — set `destination_layer: landingzone` instead of `unstructured` on the `chunk_documents` task. Everything upstream (`parse_documents`, chunking options) is identical.

### 🏗️ Architecture

```mermaid
flowchart LR
    ext["External System<br/>(S3, Azure, SFTP, ...)"]

    subgraph el["EL Framework"]
        t1["① copy_files"]
        t2["② parse_documents"]
        t3["③ chunk_documents<br/><b>destination_layer: landingzone</b>"]
    end

    lz[("Landingzone<br/>Parquet chunks")]

    subgraph snow["Snowflake"]
        st["④ dbt load<br/>ST_..._CHUNKS table"]
        cs["⑤ Cortex Search Service<br/>CS_..."]
    end

    agent["Cortex Agent / RAG app"]

    ext --> t1 --> t2 --> t3 --> lz --> st --> cs --> agent

    style t3 fill:#fff3cd
    style lz fill:#e1f5ff
    style st fill:#e8f5e9
    style cs fill:#e8f5e9
```

| Step | Tool | What it does |
| ---- | ---- | ------------ |
| ① | `filesystem/copy_files` | Mirrors raw files into the unstructured zone (optional) |
| ② | `unstructured/parse_documents` | Converts raw files to markdown (optional) |
| ③ | `unstructured/chunk_documents` | Splits markdown into Parquet chunk rows, written to the **landingzone** |
| ④ | `dbt load` | `COPY INTO` the Parquet chunks → Snowflake Standard Layer table |
| ⑤ | Cortex Search via MCP | Indexes the chunk table for semantic retrieval |

> Steps ① and ② are optional — see [Recommended Patterns](./sources/unstructured.md#-recommended-patterns). When source files are already markdown, run only `chunk_documents`.

---

### ✂️ Step ③ — Chunk to the landingzone

Point `chunk_documents` at the markdown source and set `destination_layer: landingzone`. The chunk rows are written as **Parquet** files, which `dbt load` ingests natively.

```yaml title="el/snowflake_unstructured.yml" hl_lines="23"
stage:
  sources:
    unstructured:
      chunk_documents:
        - table_name: product_docs_chunks
          bucket_url: "<path to parse_documents output>/"
          file_pattern: "^.*[.]md$"
          is_nested_folder: true
          is_file_incremental: true
          chunk_backend: chonkie
          chunk_by: sentence
          chunk_size: 384
          chunk_overlap: 40
          tokenizer: Snowflake/snowflake-arctic-embed-m

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: my_app
      business_domain_code: ict
      destination_layer: landingzone
```

!!! tip "Match the tokenizer to Cortex Search"
    Set `tokenizer: Snowflake/snowflake-arctic-embed-m` so `chunk_size` is measured in the same subword units Cortex Search uses to embed. This keeps chunks within the embedding model's window.

The Parquet chunk files land at the landingzone path (see [Destination](./destination.md#landingzone)):

- **Azure:** `az://<region_code>landingzone/<application_data_source_code>/snowflake_unstructured/product_docs_chunks/`
- **AWS:** `s3://<landingzone_bucket_name>/<env>/<domain_code>/<application_data_source_code>/snowflake_unstructured/product_docs_chunks/`

Each row carries the [`chunk_documents` output schema](./sources/unstructured.md#-chunk_documents-output-format): `text`, `chunk_index`, `chunk_description`, `source_file`, `load_id`, `file_id`.

---

### 🧱 Step ④ — Load the chunks into Snowflake with `dbt load`

Define a `dbt load` source that `COPY INTO`s the Parquet chunks from the landingzone into a Standard Layer table. Use `file_type: PARQUET` and list the chunk columns. See [Landingzone to Standard Layer](../dbt/user_guide/landingzone_to_standard_layer.md) for the full LZ → RL → SL flow.

=== "ee_my_app_chunks_sources.yml"
    ```yaml
    sources:
      - name: ee_my_app
        database: db_sl_ee
        schema: sl_ict
        loaded_at_field: DT_INGESTION_TIMESTAMP
        tables:
          - name: ut_product_docs_chunks
            config:
              enabled: true
            external:
              # Landingzone to Raw layer metadata
              is_file_mandatory: False
              region_code: ee
              application_data_source_code: my_app
              business_domain_code: ict
              sub_folder_path: snowflake_unstructured/product_docs_chunks
              file_name_startswith: product_docs_chunks
              data_layer: raw
              copyinto_mode: concat

              # COPY INTO metadata
              file_type: PARQUET
              pattern: ".*[.]parquet.*"
              file_format: "( TYPE=PARQUET )"
              copy_options: "on_error = continue, force = true"
    ```

=== "st_product_docs_chunks.sql"
    ```sql
    select *
    from {{ stla_utils.source('ee_my_app','ut_product_docs_chunks') }}
    where {{ stla_utils.incremental_logic(this) }}
    ```

=== "st_product_docs_chunks.yml"
    ```yaml
    version: 2
    models:
      - name: st_product_docs_chunks
        description: Retrieval-ready document chunks for Cortex Search
        config:
          materialized: format_check
        columns:
          - name: TEXT
            data_type: VARCHAR
            description: Chunk text content
          - name: CHUNK_INDEX
            data_type: INTEGER
            description: Zero-based chunk position within the source file
          - name: CHUNK_DESCRIPTION
            data_type: VARCHAR
            description: Heading-derived label for the chunk
          - name: SOURCE_FILE
            data_type: VARCHAR
            description: Relative path of the source markdown file
          - name: LOAD_ID
            data_type: VARCHAR
            description: Pipeline run identifier
          - name: FILE_ID
            data_type: VARCHAR
            description: Unique source file identifier within the run
    ```

This yields a Standard Layer table `DB_SL_EE.SL_ICT.ST_PRODUCT_DOCS_CHUNKS`.

---

### 🔍 Step ⑤ — Deploy a Cortex Search service

Index the chunk table with a **Cortex Search service**, deployed declaratively through the [MCP Server deployment framework](../snowflake_mcp/mcp_deployment.md). Search on the `TEXT` column and expose the metadata columns as attributes for filtering.

```yaml title="snowflake/mcp_server_ict_main/cortex_search_service.yml"
mcp_server_name: MCP_SERVER_ICT_MAIN
schema: ICT
objects:
  - object_type: CORTEX SEARCH SERVICE
    object_name: CS_ICT_PRODUCT_DOCS
    is_add_into_mcp_server: true
    ddl_sql: |
      CREATE OR REPLACE CORTEX SEARCH SERVICE DB_CORTEX.ICT.CS_ICT_PRODUCT_DOCS
        ON TEXT
        ATTRIBUTES CHUNK_DESCRIPTION, SOURCE_FILE, CHUNK_INDEX
        WAREHOUSE = WH_CORTEX
        TARGET_LAG = '1 hour'
        EMBEDDING_MODEL = 'snowflake-arctic-embed-m-v1.5'
        AS (
          SELECT
            TEXT,
            CHUNK_DESCRIPTION,
            SOURCE_FILE,
            CHUNK_INDEX
          FROM DB_SL_ICT.SL_ICT.ST_PRODUCT_DOCS_CHUNKS
        );
```

Setting `is_add_into_mcp_server: true` registers the service as a `CORTEX_SEARCH` tool on the MCP server, where a [Cortex Agent](../snowflake_mcp/mcp_deployment.md#-agent) or any RAG application can query it.

!!! note "Database in `ddl_sql`"
    Always write `DB_CORTEX` as the database in `ddl_sql` — the deployment framework rewrites it with the correct environment suffix. The `AS (SELECT …)` source query references your Standard Layer database (`DB_SL_ICT`) directly. See the [MCP deployment rules](../snowflake_mcp/mcp_deployment.md#-schema--environment-resolution).

---

### 🔄 End-to-end orchestration

Chain the steps as Airflow tasks: the EL chunk task lands Parquet in the landingzone, `dbt load` ingests it, and the Cortex Search service refreshes automatically on its `TARGET_LAG`.

```yaml title="airflow/dags.yml"
dags:
  - dag_name: snowflake_unstructured
    tasks:
      - task_name: chunk_to_landingzone
        command_type: el run
        config_yml_path: el/snowflake_unstructured.yml
        source_type: unstructured
        resource_name: chunk_documents

      - task_name: load_chunks_to_snowflake
        command_type: dbt load
        task_depends_on: previous
```

> The Cortex Search service keeps itself current within its `TARGET_LAG` window, so no explicit refresh task is needed after `dbt load` — new chunks become searchable automatically.

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../elt_introduction.md).
- [EL Introduction](./introduction.md) — how Extract-and-Load works
- [Config YML file explained](./yaml_config_file_explained.md) — `destination_layer` and config basics
- [Supported sources — Summary](./sources/summary.md) — filesystem and unstructured sources
