
## 🧭 Destination Configuration

The `destination` section is **mandatory for all source types**. It defines where the extracted files will be stored and ensures **consistent data storage and retrieval** across the platform. You can see [yaml_config_file_explained](./yaml_config_file_explained.md) for examples of how to configure this section.

## 🌍 File System (default Destination)

framework supports a **file system** destination by default, meaning:

- Local filesystem for development and testing.
- Cloud storage (e.g., Azure Blob Storage, AWS S3) for stage/production.

The switch between local and cloud storage is automatically managed based on the execution environment.

### 📍 Key Parameters

- `region_code`: Region of the destination (e.g., EE, NA)
- `application_data_source_code`: Identifier of the source application
- `business_domain_code`: Business domain the data belongs to
- `confidentiality_tag`: Data sensitivity level (e.g., pi, c3)
- `destination_layer`: Target data layer for the extracted files. Options: `raw_layer`, `landingzone`, `standard_zone`, `unstructured`. Default: `landingzone`
- `dataset_name` *(optional)*: Overrides the dataset folder in the destination path. Defaults to the el yml config file name (see [Optional: dataset_name](#optional-dataset_name)).

These values are used to automatically generate the **destination path** for the extracted files.

### 🗂️ Destination Paths by Cloud

#### `landingzone`

- **Azure:**
  ```
  az://<region_code>landingzone[-pi|c3]/<application_data_source_code>/<el_yml_config_file_name>/<table_name>
  ```

- **AWS:**
  ```
  s3://<landingzone_bucket_name>_[-pi|c3]/<env>/<domain_code>/<application_data_source_code>/<el_yml_config_file_name>/<table_name>
  ```

!!! tip "File Format"
    Extracted files are saved as **Parquet** files with the following naming convention:  
    ```
    <table_name>_<load_id>_<file_id>.parquet_<YYYY><MM><DD><HH><mm><ss>
    ```

#### `raw_layer`

- **Azure:**
  ```
  az://<domain_code>[-pi|c3]/data/raw/<region_code>/<application_data_source_code>/<table_name>
  ```

- **AWS:**
  ```
  s3://<datalake_bucket_name>_[-pi|c3]/<env>/<domain_code>/raw/<application_data_source_code>/<table_name>
  ```

!!! warning "Raw Layer Usage"
    The `raw_layer` destination is primarily intended for use with `dbt load` operations. It is **not recommended** to use this layer for standard EL extractions.


#### `standard_zone`

- **Azure:**
  ```
  az://<domain_code>[-pi|c3]/data/standard/<region_code>/<application_data_source_code>/<table_name>
  ```

- **AWS:**
  ```
  s3://<datalake_bucket_name>_[-pi|c3]/<env>/<domain_code>/standard/<application_data_source_code>/<table_name>
  ```

!!! warning "Standard Zone Usage"
    The `standard_zone` destination is primarily intended for use with `dbt load` operations. It is **not recommended** to use this layer for standard EL extractions.


#### `unstructured`

- **Azure:**
  ```
  az://<domain_code>[-pi|c3]/data/unstructured/<region_code>/<application_data_source_code>/<table_name>
  ```

- **AWS:**
  ```
  s3://<datalake_bucket_name>_[-pi|c3]/<env>/<domain_code>/unstructured/<application_data_source_code>/<table_name>
  ```

!!! tip "Unstructured Zone with Databricks"
    The `unstructured` zone is mounted as a Databricks volume, enabling direct file access through Databricks notebooks and jobs. A common pattern is to use EL jobs to copy files from various sources into the unstructured zone, then leverage Databricks to process them directly—particularly useful for ML and GenAI workflows where raw, unstructured data needs to be processed flexibly.


### 🗂️ Layout

The `layout` parameter defines the **file path structure and naming pattern** for extracted files in the destination. This allows you to customize how files are organized and named.

!!! warning "Custom Layout Override"
    By default, the framework uses below default layout logic and **ignores custom layout configurations**. To use a custom layout, you must set the environment variable:
    ```bash
    DLT_USE_CUSTOM_DESTINATION_LAYOUT='true'
    ```
    Without this setting, any custom layout you define will be overridden by the framework's default behavior (except for custom source).

#### Default Layout

```text
{table_name}/{table_name}_{load_id}_{file_id}.{ext}_{YYYY}{MM}{DD}{HH}{mm}{ss}
```

This creates files with paths like:

```text
my_table/my_table_1234567890_0.parquet_20231125143022
```

#### Layout with Partition ID

When `partition_id` is specified, the layout automatically adapts to:

```text
{table_name}/{table_name}_{partition_id}_{load_id}_{file_id}.{ext}_{airflow_date_suffix}
```

This creates files with paths like (e.g: for partition_id `france`):

```text
my_table/my_table_france_1234567890_0.parquet_20231125143022
```

#### Available Placeholders

- `{table_name}`: Name of the table being extracted
- `{load_id}`: Unique identifier for the load operation
- `{file_id}`: Incremental file identifier within a load
- `{ext}`: File extension (e.g., parquet, csv, jsonl)
- `{YYYY}{MM}{DD}{HH}{mm}{ss}`: Timestamp components
- `{partition_id}`: Partition identifier (when configured)
- `{airflow_date_suffix}`: Airflow execution date (when running in Airflow)

!!! info "Airflow Integration"
    When running in Airflow, the framework automatically uses `AIRFLOW_CTX_EXECUTION_DATE` for the date suffix, ensuring consistent timestamps across retries and partition runs.

---

### 📜 Schema Contract

The `schema_contract` setting defines how schema changes are handled during extraction:

- `fail`:  
  Extraction will **fail** if the schema does not match.

- `add_new_column` (Default & Recommended):  
  Allows adding new columns. Dropped columns will be backfilled with `null`.

- `sync_all_columns`:  
  All columns will be synced (add/drop).  
  🔒 **Only available in `stage` and `lab` environments.**

!!! warning "Use with DBT Load"
    If you use `add_new_column`, be aware that DBT will not recognize the new columns added by EL during the `dbt load` process unless it is explicitly configured to do so.

---

### ✍️ Write Disposition

Controls how data is written to the destination:

- `append` (default):  
  Adds new data to the existing files.  
  🔄 Only supported mode for file-based destinations.

- `replace`:  
  Overwrites existing data.

---

### 📂 Loader File Format

You can specify a `loader_file_format` to control the format of the files generated by el-framework:

- `parquet` (default): Files will be saved in Parquet format.
- `csv`: Files will be saved in CSV format.

---

### 📐 Optional: Table Format

You can specify a `table_format` to control how destination tables are stored:

- `iceberg`

This is optional and may be useful in advanced data lake scenarios. (Not supported)

---

### 🏷️ Optional: dataset_name

By default, the framework derives the **dataset** segment of the destination path from the **el yml config file name** (the file stem). For example, `el/my_config.yml` produces paths under `.../<application_data_source_code>/my_config/<table_name>/`.

Set `dataset_name` in the filesystem destination to override this and decouple the dataset folder from the config file name:

```yaml title="el/my_config.yml"
destination:
  filesystem:
    dataset_name: custom_dataset_name
    region_code: ee
    application_data_source_code: el_test
    business_domain_code: ict
```

With the example above, extracted files land under:

```text
.../<application_data_source_code>/custom_dataset_name/<table_name>/
```

!!! info "Consistency with Snowflake"
    This mirrors the existing `dataset_name` option on the Snowflake destination, giving a consistent way to control the dataset/schema name across destination types.

---

### 🔒 Optional: el_out_destination_bucket_url

This parameter is used to specify the destination bucket URL for `el out` operations.

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../elt_introduction.md).
- [EL Introduction](./introduction.md) — how Extract-and-Load works
- [Config YML file explained](./yaml_config_file_explained.md) — full config reference
- [Lakehouse out to other destinations](./sources/el_out.md) — `el out` to external buckets
