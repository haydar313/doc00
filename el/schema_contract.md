
# 🧾 Schema Contract in EL Framework

`dlt` supports automatic schema evolution at the destination by inferring structure and data types from incoming data. However, to ensure **schema control and stability**, the EL Framework enforces a **schema contract** with strict behavior (`fail` by default).  

This contract is version-controlled and lives in the code repository, enabling traceable schema changes and consistent data modeling across environments. --> This is **mandatory** for production.

---

## 🛠️ Generate Schema Contract (in Local Mode)

When running an EL job [locally](get_started_in_local_mode.md), a **schema contract YAML file** is **automatically generated** for each [YAML config file](yaml_config_file_explained.md). It is saved under the `_schema/` directory.

**Example schema contract:**
```yaml 
version: 3
engine_version: 10
name: sql_tables
tables:
  taoiz105:
    columns:
      codmerc:
        nullable: true
        data_type: text
      marcveic:
        nullable: true
        data_type: text
      modello:
        nullable: true
        data_type: text
      fambud:
        nullable: true
        data_type: text
      codsalcomod:
        nullable: true
        data_type: text
    write_disposition: append
    schema_contract:
      tables: evolve
      columns: freeze
      data_type: freeze
    resource: taoiz105
settings:
  schema_contract:
    tables: evolve
    columns: freeze
    data_type: freeze
```

---

!!! warning "Can't run in local mode?"
    If you're **unable to run locally** to generate the contract, you can:
    
    1. Run the job in [Airflow mode](airflow_mode.md) with `schema_contract` set as `sync_all_columns`
    2. Copy the generated schema contract (YAML) file from the destination cloud storage into your local `_schema/` folder

    🆘 Need help? Reach out in the `ELT Framework` Teams channel.

---

## ⚙️ Configure Schema Contract Behavior

In your [YAML config file](yaml_config_file_explained.md), configure schema contract behavior under the `destination` section:

```yaml
destination:
  filesystem:
    schema_contract: add_new_column  # or fail / sync_all_columns
```

| Value              | Behavior                                                                 |
|-------------------|--------------------------------------------------------------------------|
| `fail`            | ❌ Enforce schema strictly. Job fails if schema doesn't match.            |
| `add_new_column`  | ➕ Allows adding new columns. Dropped columns will appear as `null`.      |
| `sync_all_columns`| 🔄 Fully sync schema (add/remove/modify columns) based on source.         |

---

## ❗ Behavior on Schema Mismatch

With `schema_contract: fail`, if the incoming schema does **not match** the contract, `dlt` will:

1. 🚫 Throw a detailed schema mismatch error
2. 🛑 Stop pipeline execution
3. ✅ Require manual schema contract update

---

### 🔁 How to Update Schema Contract

If a schema update is needed:

1. Temporarily set `schema_contract: sync_all_columns` in your config
2. Re-run the EL job **locally** to regenerate the schema contract
3. Review and commit the new schema file
4. Revert the contract setting back to `fail` (optional but recommended)

!!! warning "Hand-editing a column hint may not take effect (version_hash gotcha)"
    Prefer regenerating the schema (above). If you **hand-edit** a committed
    `_schema/*.schema.yaml`, dlt may silently ignore your change on any pipeline that
    already has stored state.

    dlt decides whether to re-adopt a changed import schema by comparing its
    **`version_hash`** to the one it stored (`_imported_version_hash`). That hash is
    computed from the schema structure but does **not** include every column hint —
    notably **`timezone`**. So editing *only* a column's `timezone` (e.g. `true → false`)
    leaves `version_hash` unchanged, dlt takes the "no re-import" path, and keeps the old
    stored schema — surfacing as a freeze error like:

    ```
    Contract on `data_type` ... is violated ...
    Existing column: {..., 'timezone': True}   Incoming column: {..., 'timezone': False}
    ```

    Clearing pipeline state (PVC / S3 `_dlt_version`) does not reliably help either, because
    the hash is still unchanged. To force re-import, make a **hash-affecting** edit alongside
    the hint change — e.g. add a `description:` to the column (or change `nullable`) — and
    update the file's `version_hash` to the new value. dlt then re-imports
    (`replace_schema_content`) and adopts your corrected column.

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../elt_introduction.md).
- [EL Introduction](./introduction.md) — how Extract-and-Load works
- [Config YML file explained](./yaml_config_file_explained.md) — where schema_contract is set
- [Pipeline state](./pipeline_state.md) — how incremental state is tracked
