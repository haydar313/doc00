
# 🕰️ Extracting Large Historical Data Or Large Tables

It is a common requirement to extract large volumes of historical data from source systems or a large table without incremental columns available. This document explains how to handle those use case using the **EL Framework**.

---

## Large Historical Data with Incremental Columns

### ⚙️ `el_init` and `el_run` – Concepts

When running EL tasks in **Airflow**, the EL Framework supports different `command_type` modes (configured in [task config](../dbt/user_guide/setup_pipeline.md#tasks-configuration)):

#### 🔹 `el_init`

Used for **initial extraction** of large historical datasets using:

- `cursor_field`
- `initial_value`
- `end_value`

This mode is:

- **Stateless** – it does not persist load state.
- Designed to **run once**.
- Best suited for **backfilling large datasets**.

> ⚠️ **Supported Source Types**  
> `el_init` is currently **only supported** for the `sql_database` source type.

#### 🔸 `el_run`

Used for regular, **incremental or full** extraction. It is:

- **Stateful** (for incremental mode).
- Designed to run **daily or hourly**.
- Supports both incremental and full loads.

### 🔄 Comparison: `el_init` vs `el_run`

| Feature            | `el_init`                      | `el_run`                           |
|--------------------|--------------------------------|------------------------------------|
| Use case           | Historical data extraction     | Regular incremental or full loads  |
| State tracking     | ❌ Stateless                    | ✅ Stateful                         |
| Run frequency      | One-off                        | Scheduled (daily/hourly)           |
| Source support     | `sql_database` only            | All supported sources              |

![Comparison Diagram](./images/el_init_and_el_run.png)

### 📁 Example Usage

![Usage Diagram](./images/el_init_and_el_run_example.png)

### 🔧 `el_init` and `number_of_partitions`

> ✅ **Recommended Best Practice**

- Use the `number_of_partitions` option to **parallelize** extraction.
- Partitions are based on `cursor_field`, `initial_value`, and `end_value`.
- Higher partition counts = smaller task sizes, better parallelism.

> ⏱️ **Guideline**  
> Aim for **each partition task to finish within 2 hours**. Estimate partition count based on:

  - Volume of historical data  
  - Throughput and latency of the source system  

---

## Large table without Incremental Columns

!!! warning "Only SQL Tables are supported"
    Currently, only SQL tables are supported for partitioning.

### ⚙️ `el partition` concept

`el partition` will divide the data into smaller, more manageable partitions for processing. This is particularly useful for large tables without incremental columns, as it allows for parallel processing at the Airflow task level, enabling better resource utilization and faster processing times. Below is an example DAG showing how the `el partition` concept will be implemented.

![Example DAG](./images/el_partition_dag_example.png)

### 📁 Example Usage

EL config yml file:

```yaml hl_lines="18" title="el/postgres_el_partition.yml"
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
        - table_name: mdt_table_business_terms_mapping
          schema_name: dg_metadata
          is_incremental: False
          chunk_size: 1_000
          el_partition_query: select distinct gn_table_database_name from dg_metadata.mdt_table_business_terms_mapping
 
  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_framework_test
      business_domain_code: ict
```

dags config:

```yaml hl_lines="6 9" title="airflow/dags.yml"
dags:
  - dag_name: el_partition_postgres
    tasks: 
      - task_name: postgres_test_el_partition
        config_yml_path: el/postgres_el_partition.yml
        command_type: el partition
        source_type: sql_database
        resource_name: sql_tables
        number_of_partitions: 4

```

### 🗃️ File layout including partition ID

`el partition` will include the partition ID in file names, following the pattern:

```
{table_name}/{table_name}_{partition_id}_{load_id}_{file_id}.{ext}_{airflow_date_suffix}
```

**Note:** The `airflow_date_suffix` is automatically populated with the Airflow task’s execution date, ensuring the file timestamp suffix is consistent across all partitions.

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../elt_introduction.md).
- [EL Introduction](./introduction.md) — how Extract-and-Load works
- [Pipeline state](./pipeline_state.md) — how stateful runs track progress
- [Config YML file explained](./yaml_config_file_explained.md) — cursor_field and incremental settings
