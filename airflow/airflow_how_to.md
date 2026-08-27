
## 🚀 Introduction

When defining a DAG (Directed Acyclic Graph) in Airflow, you define the key elements of your workflow:

- **Schedule**: When should the DAG run?
- **Tasks**: What actions should be executed?
  - Each task uses an `Operator`, depending on its purpose:
    - Use `dbt_task_run` from `StellantisOperatorsFactory` to trigger a dbt pipeline
    - ...
- **Task Dependencies**: In what order should tasks be executed?
- **DAG Dependencies**: Should this DAG be triggered by another DAG?
- **Alerting**: How to notify the team on failures?

> 🧩 Need a custom operator? You can request one via the `StellantisOperatorsFactory`. [Learn more here](./airflow_operators_factory.md).

This guide walks you through all of the above points.

---

## 📝 How to Write a DAG File

### 1️⃣ DAG File Naming Convention

Create your DAG as a Python file in your repo’s `airflow/dags` folder, following this format:

```
{framework code}_{domain code}_{project code}--{dag name}.py
```

**Example**: `dbt_scm_ifast--data_allocation.py`

| Part             | Example      | Description                      |
|------------------|--------------|----------------------------------|
| Framework Code   | `dbt`        | e.g. `dbt`, `stellai`            |
| Domain Code      | `scm`        | See [domain code list](../../lhs_reference/business_domain_code.md) |
| Project Code     | `ifast`      | Short identifier for the project |
| DAG Name         | `data_allocation` | Short and meaningful             |

❗ **Warning**: If you don’t follow the naming convention, your DAG may not be loaded—or worse, auto-deleted by admin scripts.

---

### 2️⃣ StellAI Framework: Example DAG

Here’s an example DAG using the `DatabricksRunNowOperator`:

```python
# airflow/dags/stellai_afs_project--daily_refresh.py

import os
from datetime import datetime
import pendulum
from airflow import DAG
from airflow.providers.databricks.operators.databricks import DatabricksRunNowOperator

DAG_ID = os.path.splitext(os.path.basename(__file__))[0]
DOMAIN = DAG_ID.split("--")[0].split("_")[1]
DATABRICKS_CONN_ID = f'databricks_{DOMAIN}'
EXEC_DATE = "{{ (execution_date + macros.timedelta(days=1)).strftime('%Y-%m-%d') }}"

default_args = {
    'owner': DOMAIN,
    'depends_on_past': False,
    'catchup_by_default': False
}

with DAG(
    DAG_ID,
    start_date=datetime(2024, 1, 1, tzinfo=pendulum.timezone('Europe/Amsterdam')),
    schedule_interval='@daily',
    default_args=default_args
) as dag:

    task_a = DatabricksRunNowOperator(
        task_id='example_task_a',
        job_id='xxxx-xxxx-xxxx-xxxx',
        databricks_conn_id=DATABRICKS_CONN_ID,
    )

    task_b = DatabricksRunNowOperator(
        task_id='example_task_b',
        job_id='xxxx-xxxx-xxxx-xxxx',
        databricks_conn_id=DATABRICKS_CONN_ID,
    )

    task_a >> task_b
```

➡️ [More on Airflow x Databricks usage](../databricks/stellai_template/toolbox.md#airflow)

---

### 3️⃣ ELT Framework: 

💡 **Note**: For EL/DBT frameworks, DAG files are auto-generated during CI/CD. This example is for understanding only.

---

### 4️⃣ Stellantis Airflow Operators

Custom operators (like `dbt_task_run`, `dag_trigger`, etc.) are available via [StellantisOperatorsFactory](https://github.psa-cloud.com/fmk02/airflow-operators-factory#readme). If needed, you can request new ones.

📦 For usage examples, see: [Airflow Operators Factory](./airflow_operators_factory.md)

---

## 🔗 Defining Task Dependencies

Airflow supports multiple ways to link tasks, but the preferred approach is using bitshift operators:

```python
task1 >> task2  # task1 before task2
task1 << task2  # task1 after task2
task1 >> task2 >> task3
task1 >> [task2, task3, task4]  # parallel tasks
```

📘 [More details on task dependencies](https://airflow.apache.org/docs/apache-airflow/2.8.4/tutorial/fundamentals.html#setting-up-dependencies)

---

## 🕒 Scheduling Your DAG

You can schedule your DAG using:

- Cron expressions (`"30 8,11 * * *"`)
- Presets like `@daily`, `@hourly`
- Timedeltas (`timedelta(days=1)`)

> A run is triggered after the data interval ends.

📘 [More on scheduling](https://airflow.apache.org/docs/apache-airflow/2.8.4/authoring-and-scheduling/cron.html)

---

## 🔁 Defining DAG Dependencies (Trigger from another DAG)

Airflow’s **data-aware scheduling** allows DAGs to depend on others via `Dataset`:

```python
from airflow import Dataset

with DAG(
    dag_id="my_dependent_dag",
    schedule=[Dataset("trigger/upstream_dag_id")],
    ...
) as dag:
    ...
```
> ⚠️ **Warning:** in this case, do not put **schedule_interval**, otherwise it won't work.

📘 [Data-aware scheduling](https://airflow.apache.org/docs/apache-airflow/2.8.4/authoring-and-scheduling/datasets.html)

---

## 🚨 Setting up Alerts

You can configure alerts at DAG or task level using `on_*_callbacks`. Use `TeamsAlertCallbacks` to send notifications to Microsoft Teams.

✅ Already integrated for `dbt_task_run`:

```python
    dbt_run_sl = OperatorsFactory.dbt_task_run(
        ...
        teams_webhook_url=ALERT_URL  # MS Teams incoming webhook
    )
```

⚠️ For `Stellai`, Teams alert support will be added soon.

---

## 🗂 Where to Place DAG Files

All DAGs must be placed in your project repo under:

```
airflow/dags/your_dag_file.py
```

The CI/CD pipeline will copy this file to the `airflow-dags` directory on Azure Blob Storage.

✅ To delete a DAG: remove the file from your repo and CI/CD will handle it.

⏳ DAGs may take a few minutes to show up in the Airflow UI.

!!! tip "DBT Users"
    DAG deployment is handled in the [DBT CD pipelines](../dbt/cicd/project_cicd_pipelines.md#cd-pipelines).

!!! tip "StellAI Users"
    See [StellAI DAG deployment](../databricks/cicd_databricks.md#step-4--send-job-to-airflow).

---
