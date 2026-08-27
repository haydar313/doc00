
# 🌀 Introduction to Apache Airflow

## What is Apache Airflow?

Apache Airflow is an open-source platform that helps you **programmatically author, schedule, and monitor** workflows. It was originally developed by Airbnb in 2014 to handle complex data pipelines and has since become a widely adopted tool in the data engineering ecosystem.

---

## 🚀 Why Use Apache Airflow?

Airflow lets you define your workflows using Python, offering several advantages:

- **Dynamic** – Workflows are written in Python code, allowing full control and conditional logic.
- **Extensible** – Easily create your own operators, sensors, hooks, and plugins.
- **Scalable** – Designed to run on distributed systems with scalable workers and schedulers.
- **Flexible** – Built-in support for parameterization using Jinja templating.

---

## 🧠 Core Concepts

### 📌 DAG (Directed Acyclic Graph)

A **DAG** is the backbone of any Airflow pipeline. It’s a collection of tasks with explicit execution order and schedule.

Here's an example DAG with four tasks:

![Example DAG](./img/basic-dag.png)

It shows:

- Tasks A, B, C, and D
- Their execution dependencies
- The frequency of the DAG, e.g. "every 5 minutes" or "daily since Jan 1, 2020"

### ⚙️ Task

A **Task** is the smallest unit of execution in Airflow. Each task represents a single runable action, such as executing a script, loading data, or triggering an API.

Tasks belong to a DAG and are linked via upstream/downstream dependencies.

### 🛠 Operators

**Operators** are templates that define what kind of work a task does. Airflow includes a wide variety of operators:

- `BashOperator`, `PythonOperator`, `EmailOperator`, `PostgresOperator`, and more
- Custom operators can be created for your specific use case

🔗 [Explore built-in Operators and Hooks](https://airflow.apache.org/docs/apache-airflow/stable/operators-and-hooks-ref.html)

### 🕐 Sensors

**Sensors** are a special kind of operator that **wait for a condition to be met** before proceeding. Examples:

- Wait for a file to appear
- Wait for an external system to complete a job
- Wait until a specific time

Once the condition is met, the sensor "succeeds" and downstream tasks continue.

### 📊 UI

Airflow ships with a powerful **web-based UI** for:

- Viewing DAGs and their task statuses
- Triggering manual runs
- Inspecting logs
- Debugging task failures

It provides deep visibility into both current and historical DAG executions.

---

## 🔍 Want to Learn More?

Check out the [Airflow Core Concepts documentation](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/index.html) for a deeper dive into DAGs, tasks, operators, scheduling, and more.

---