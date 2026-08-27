
# 🧠 DLT Pipeline State

This document explains how the **DLT pipeline state** works within the EL Framework and how it enables features like **incremental extraction**.

---

## 📦 What Is Pipeline State?

The **DLT pipeline state** is persistent metadata saved alongside your data. It allows your pipeline to **remember values between runs**, making it essential for tasks like **incremental extraction**.

In EL Framework, the state is typically stored as a **file within the destination path**.

📚 Learn more from the official [DLT documentation](https://dlthub.com/docs/general-usage/state).

---

## ✅ Use Case: Incremental Extraction

The pipeline state is primarily used to support **incremental data extraction**:

- For **SQL-based sources**, enable it using the `is_incremental` flag in the YAML config.
- For **file-based sources**, incremental behavior is automatically handled based on the file’s **last modified timestamp**.

!!! tip "Incremental by Default"
    If configured, the pipeline automatically uses the state for incremental logic.

---

## 🏷️ How Is the Pipeline State Identified?

The remote state is uniquely identified by the `pipeline_name`, auto-generated using this format:

```
el_<domain_name>_<project_name>--<config_yml_file_name>_<task_name>
```

### Example

Given:

- Domain: `mfg`
- Project: `myproject`
- Config file: `myconfig.yml`
- Task name: `my_table_1`

The pipeline name becomes:

```
el_mfg_myproject--myconfig_my_table_1
```

🔐 This naming ensures **uniqueness per pipeline**. Each resource inside a pipeline uses its own **namespace** within the shared state file.

---

## ⚙️ How It Works

1. **Pipeline startup**  
   → Loads the existing state from the destination.  
   → [State Sync Reference](https://dlthub.com/docs/general-usage/state#syncing-state-with-destination)

2. **During run**  
   → Uses state to determine what to extract incrementally.

3. **After run**  
   → Writes an updated state file back to the destination.

---

## 📄 Example: State File Format

State files follow this naming pattern:

```
<pipeline_name>_<load_id>_<other_id>.jsonl
```

Example content:

```jsonl
{
  "version": 1,
  "engine_version": 4,
  "pipeline_name": "el_mfg_myproject--myconfig",
  "state": "eNqVklFP2zAQx7+Lnwu0r...",
  "created_at": "2025-03-17T09:07:47.691886+00:00",
  "_dlt_load_id": "1742202214.9708834"
}
```

🧩 The `state` value is **base64 encoded**.

You can decode it like this:

```python
from el_fmk.local_mode.helpers import decode_state_str

decoded_state = decode_state_str(state_str="your_encoded_state_here")
print(decoded_state)
```

---

## 🗃️ Isolate State per Table

Each resource already has a separate namespace in the state, but if you want **per-table isolation** at the task level, use `if_one_table_per_task`.

!!! tip "How to Isolate State per Table (Airflow)"
    In Airflow, enable this via DAG config:

    ```yaml
    if_one_table_per_task: true
    ```

This forces each table to be processed by its own pipeline task, ensuring a clean, isolated state tracking setup.

---

## 🧹 Clean Pipeline State (for Development)

During development or troubleshooting, you may want to reset the incremental logic by deleting the saved pipeline state.

📁 The state files are stored under:

```
<destination_root>/_dlt_pipeline_state/
```

🖼️ Example view:

![Pipeline State Folder](../images/pipeline_states.png)

---

### 🔥 How to Delete State

To remove the state manually:

```bash
rm -rf /your/destination/path/_dlt_pipeline_state
```

!!! warning "Caution in Production"
    Deleting pipeline state resets incremental logic.  
    **Avoid doing this in production** unless absolutely necessary!

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../elt_introduction.md).
- [EL Introduction](./introduction.md) — how Extract-and-Load works
- [Extract large history data or large tables](./el_init_and_el_run.md) — `el_init` and partitioning
- [Schema and data contracts](./schema_contract.md) — schema control alongside state
