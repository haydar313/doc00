
# 🏗️ Airflow Operators Factory

This document describes the **Airflow Operators Factory**, a utility class designed to orchestrate workflows across different Lakehouse platforms within Stellantis.

The `OperatorsFactory` class provides methods to initialize various custom Airflow operators used across Stellantis pipelines. By centralizing operator definitions, it ensures consistency, simplifies DAG creation, and promotes reuse.

---

## 📦 Usage

To use the factory in your DAG:

```python
from airflow_operators_factory.StellantisOperatorsFactory import OperatorsFactory
```

---

## 🔧 Available Factory Methods

### 🧩 `dag_trigger`

Creates an `EmptyOperator` to trigger another DAG via dataset outlet.

**Parameters:**

- `task_id` *(str)* – ID of this task.
- `dag_id` *(str)* – ID of the DAG to trigger.
- `alerts` *(DGToolAlertCallbacks, optional)* – Optional custom alert callbacks.
- `teams_webhook_url` *(str, optional)* – Microsoft Teams webhook for notifications.
- `trigger_rule` *(str, optional)* – Default is `"all_success"`.

**Returns:**  
→ `EmptyOperator`

---

### 🔷 `dbt_task_run`

Creates a Kubernetes operator to run **dbt tasks** in a Snowflake environment.

**Parameters:**

- `append_options` *(str, optional)* – Extra CLI options.
- `run_id` *(str, optional)* – Identifier for the run.
- `**kwargs` – Platform-specific arguments. Supports `trigger_rule` *(str, optional)* to control the Airflow trigger rule (default `"all_success"`).

**Returns:**  
→ KubernetesOperator

---

### ⚙️ `el_task_run`

Executes an **Extract & Load** (EL) task using Kubernetes.

**Parameters:**

- `append_options` *(str, optional)* – Extra CLI options.
- `run_id` *(str, optional)* – Identifier for the run.
- `**kwargs` – Platform-specific arguments. Supports `trigger_rule` *(str, optional)* to control the Airflow trigger rule (default `"all_success"`).

**Returns:**  
→ KubernetesOperator

---

### 🪄 `empty_task`

Creates a basic `EmptyOperator`.

**Parameters:**

- `**kwargs` – Supports `task_name` and other args.

**Returns:**  
→ `EmptyOperator`

---

### 📁 `file_sensor`

Watches for files in Azure Storage using `AzureFileSensor`.

**Parameters:**

- Includes: `trigger_name`, `cloud`, `container_name`, `prefix`, `timeout`, `poke_interval`, etc.

**Returns:**  
→ `AzureFileSensor`

---

### 🔁 `replication_sensor`

Monitors Snowflake data replication.

**Parameters:**

- Includes: `trigger_name`, `replication_view_full_name`, `timeout`, `poke_interval`, etc.

**Returns:**  
→ `ReplicationSensor`

---

### 🏗️ `adf_sensor`

Monitors Azure Data Factory pipeline execution.

**Parameters:**

- Includes: `trigger_name`, `dag_id`, `timeout`, `poke_interval`, etc.

**Returns:**  
→ `AdfSensor`

---

### 📣 `dgtool_callbacks`

Generates a `DGToolAlertCallbacks` instance for alerting.

**Parameters:**

- `**kwargs` – Custom configuration options.

**Returns:**  
→ `DGToolAlertCallbacks`

---

### 🔥 `databricks_workflow_run`

Runs a job in **Databricks**.

**Parameters:**

- `task_id` *(str)* – Task ID.
- `domain_name` *(str)* – Databricks domain. For NA platforms this is the `business_domain_code` (dbt-fmk passes it automatically).
- `platform` *(str)* – Platform identifier (e.g. `lakehouse_na`, `snowflake_na`), used to resolve the Databricks connection id. Passed automatically by dbt-fmk dag gen.
- `job_id` *(str, optional)* – Databricks job ID.
- `job_name` *(str, optional)* – Databricks job name (must be unique).
- `**kwargs` – Additional arguments.

**Returns:**  
→ Databricks workflow operator

**Note:** At least one of `job_id` or `job_name` is required.

**Databricks connection id naming:**

The Airflow connection id is derived from `platform` and `domain_name`:

- NA platforms (`lakehouse_na`, `snowflake_na`, `snowflake_na_cdp`) → `databricks_sp_<business_domain_code>` (e.g. `databricks_sp_ict`).
- All other platforms → `databricks_<domain_name>`.

When provisioning the Airflow connection for an NA Databricks task, name it following the `databricks_sp_<business_domain_code>` convention.

---

### 💎 `td_workflow_run`

Executes a **Treasure Data** workflow.

**Parameters:**

- `task_id` *(str)* – Task ID.
- `workflow_endpoint` *(str)* – TD API endpoint.
- `workflow_timeout` *(int, optional)* – Max time to wait.
- `**kwargs` – Custom arguments including `task_name`.

**Returns:**  
→ `TdWorkflowOperator`

---

### 🏭 `foundry_schedule_run`

Triggers a schedule in **Foundry** and optionally tracks build status.

**Parameters:**

- `base_url` *(str)* – Foundry base URL.
- `schedule_rid` *(str)* – Schedule resource ID, schedule name in Foundry must follow naming convention `airflow_{stage/prod}_{domain_name}_{project_name}_{free_text}`.
- `schedule_timeout` *(int)* – Defaults to `100`.
- `if_follow_build_status` *(bool)* – Whether to wait for build completion.
- `**kwargs` – Include `project_name`, `domain_name`, etc.

**Returns:**  
→ `FoundryScheduleOperator`

---

### 📨 `orchestration_event_handler`

Handles events for hybrid orchestration.

**Parameters:**

- `event_type` *(str)* – Type of event.
- `task_name` *(str, optional)* – Task name.
- `**kwargs` – May include `dag_id`.

**Returns:**  
→ `OrchestrationEventHandler`

---

### 📊 `pbi_dataflow_refresh`

Refreshes a **Power BI dataflow** within a specified workspace.

**Parameters:**

- `task_id` *(str)* – Unique identifier for the task.
- `group_name` *(str)* – Name of the Power BI workspace (group) containing the dataflow.
- `dataflow_name` *(str)* – Name of the dataflow to refresh.
- `timeout` *(int, optional)* – Maximum time (in seconds) to wait for the refresh to complete. Default is `21600` (6 hours).
- `wait_for_termination` *(bool, optional)* – Whether to wait for the refresh to complete. Set to `False` to trigger refresh without waiting. Default is `True`.
- `check_interval` *(int, optional)* – Time interval (in seconds) between status checks. Default is `300` (5 minutes).
- `**kwargs` – Additional arguments including custom alert callbacks.

**Returns:**  
→ Power BI Dataflow Refresh Operator

!!! tip "Asynchronous Execution"
    Set `wait_for_termination=False` when you want to trigger the dataflow refresh without blocking the DAG execution. This is useful for long-running dataflows that can be monitored separately.

---

### 📊 `pbi_dataset_refresh`

Refreshes a **Power BI dataset** within a specified workspace.

**Parameters:**

- `task_id` *(str)* – Unique identifier for the task.
- `group_name` *(str)* – Name of the Power BI workspace (group) containing the dataset.
- `dataset_name` *(str)* – Name of the dataset to refresh.
- `timeout` *(int, optional)* – Maximum time (in seconds) to wait for the refresh to complete. Default is `21600` (6 hours).
- `wait_for_termination` *(bool, optional)* – Whether to wait for the refresh to complete. Set to `True` to block until completion. Default is `True`.
- `check_interval` *(int, optional)* – Time interval (in seconds) between status checks. Lower values provide faster failure detection but increase API calls. Default is `300` (5 minutes).
- `**kwargs` – Additional arguments including custom alert callbacks.

**Returns:**  
→ Power BI Dataset Refresh Operator

!!! info "Check Interval Tuning"
    The `check_interval` parameter controls how frequently the operator polls the Power BI API for status updates:
    
    - **Higher values** (e.g., `300` seconds): Reduces API load, suitable for long-running refreshes
    - **Lower values** (e.g., `60` seconds): Provides faster failure detection and more responsive monitoring

---