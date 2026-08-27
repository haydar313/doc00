
## 🧠 Airflow Context

The **Airflow context** is a dictionary that holds metadata about the currently executing DAG and its environment. This context is available inside tasks and is especially useful for retrieving runtime metadata such as the task instance (`ti`), execution date, run ID, and more.

One of the most commonly used items from the context is `ti` (task_instance), which gives access to methods and attributes of the [TaskInstance object](https://airflow.apache.org/docs/apache-airflow/stable/_api/airflow/models/taskinstance/index.html).

---

## 🛠 Accessing Context in a PythonOperator

To access the context in a `PythonOperator`, include `**context` as a parameter in your Python function. Airflow will automatically pass the context as a dictionary.

📌 Example: Print the full context dictionary

```python
from pprint import pprint
from airflow.operators.python import PythonOperator

def print_context_func(**context):
    pprint(context)

print_context = PythonOperator(
    task_id="print_context",
    python_callable=print_context_func,
)
```

---

## 🧪 Accessing Context in dbt Commands

When using the **dbt framework**, the DAG is automatically generated (see [setup pipeline guide](../dbt/user_guide/setup_pipeline.md)). In this case, you can access the Airflow context **via environment variables** within your dbt models or scripts.

### Available Environment Variables

```text
AIRFLOW_CTX_EXECUTION_DATE  # Task execution date
AIRFLOW_CTX_DAG_ID          # DAG ID
AIRFLOW_CTX_TASK_ID         # Task ID
AIRFLOW_CTX_TRY_NUMBER      # Task try number
AIRFLOW_CTX_DAG_RUN_ID      # DAG run ID
```

### Using env_var in dbt

In dbt, use the `env_var` Jinja macro to retrieve these values.

📌 Example: Accessing `AIRFLOW_CTX_EXECUTION_DATE`

```sql
{% set execution_date = env_var('AIRFLOW_CTX_EXECUTION_DATE') %}
```

🔗 Learn more about the `env_var` macro in the [dbt documentation](https://docs.getdbt.com/reference/dbt-jinja-functions/env_var).

---
