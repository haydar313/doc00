
!!! question "Need help getting started?"
    Join the **ELT Framework** Microsoft Teams to ask questions and get onboarding support from the Framework team: [**Join the Teams channel**](https://teams.microsoft.com/l/team/19%3Aqr3c7jv7MmaqE-N2pvL8j45zdYTOJJHGtIhJDBK-L-Q1%40thread.tacv2/conversations?groupId=1039de14-feb0-4a00-b543-be1e5110789a&tenantId=d852d5cd-724c-4128-8812-ffa5db3f8507).

!!! tip "Questions about the Lakehouse?"
    Ask the **ELT Framework Agent** directly for any Lakehouse-related question: [**Chat with the ELT Framework Agent**](https://ai.snowflake.com/nu14656/stellantis_azure_eunth_prod/#/ai/chat/new?db=DB_CORTEX&schema=CMN&agent=AG_ELT_FRAMEWORK).

## 🚀 Introduction to the ELT Framework

The ICT ELT Framework is a unified solution built on top of industry-standard tools like:

- [dbt (Data Build Tool)](https://www.getdbt.com/)
- [dlt (Data Load Tool)](https://dlthub.com/devel/intro)
- [TeamCity](http://ciq-integration.inetpsa.com/) (CI/CD)
- [Apache Airflow](https://airflow.apache.org/) (Orchestration)
- [Snowflake](https://www.snowflake.com/) (Data Warehouse)

It is deployed across both [AWS](https://aws.amazon.com/) and [Azure](https://azure.microsoft.com/) cloud platforms, powering pipelines for multiple Snowflake environments:

- [Snowflake Global](https://app.snowflake.com/north-europe.azure/rr67688/#/data/databases) (Azure)  
- [Snowflake Test](https://app.snowflake.com/north-europe.azure/ic17155/#/data/databases) (Azure)  
- [Snowflake EE](https://app.snowflake.com/north-europe.azure/cj17268/#/data/databases) (Azure)  
- [Snowflake LPM](https://app.snowflake.com/north-europe.azure/mz16295/#/data/databases) (Azure)  
- [Snowflake NA](https://nu14656-stellantis_aws_us_east_dataservices_prod.snowflakecomputing.com/) (AWS)  
- [Snowflake SA](https://nu14656-stellantis_aws_sa_east_prod.snowflakecomputing.com/) (AWS)
- [Snowflake MEA](https://app.snowflake.com/north-europe.azure/ek07191/#/data/databases) (Azure)  

📸  
![ELT Framework Overview](./dbt/images/elt_framework.png)

---

## 🧠 ELT Framework in ICT

Within ICT, ELT pipelines run inside our Kubernetes clusters, orchestrated by Airflow. The framework builds on top of dlt and dbt-core, with additional in-house enhancements for scalability, observability, and automation.

### 🔧 Key Features

- ✅ **Project Bootstrap Template** — Quickly scaffold new ELT projects with built-in best practices
- 🐍 **`el-fmk` SDK** — Python SDK to run and test EL jobs locally
- ⬆️ **Custom DBT Load** — Optimized load function from cloud storage to Snowflake
- 🧱 **Custom DBT Materializations** — Support for incremental loading, data quality checks, and more
- 🪄 **`dags.yml` Generator** — Declarative DAG creation with simple YAML config
- 🔁 **CI/CD** — Out-of-the-box TeamCity pipeline, no setup required
- ☁️ **Kubernetes-Backed Execution** — Jobs run in managed clusters for scalability
- 📊 **Monitoring & Alerting** — Integrated with Elastic Stack
- 📚 **Data Catalog Sync** — Auto-synchronization with [Collibra](https://stellantis.collibra.com/)
- 🗂️ **Single-Repo Pattern** — Source-controlled project with unified config for DLT, DBT, and Airflow

---

## ⚙️ Underlying Technologies

### 🐍 What is dlt?

[dlt](https://dlthub.com/docs/intro) is an open-source Python library that helps ingest data from APIs, databases, and files into structured datasets. It supports automatic schema evolution, incremental loading, and nested structures.

### 📊 What is dbt?

[dbt (Data Build Tool)](https://docs.getdbt.com/docs/introduction) lets teams transform raw data in Snowflake into meaningful data models using SQL and version-controlled logic. It brings modular, testable, and collaborative workflows to data transformations.

---

## 🔁 Activities Covered by the Framework

📈  
![ELT Activities](./dbt/images/elt_activities.png)

### 📦 Batch Mode (Standard)

The ELT framework currently supports **batch processing** with the following core capabilities:

- 📥 Extract from SQL databases, APIs, SharePoint, SFTP, and cloud storage
- 📤 Load data into Snowflake from landing zones
- 🔄 Transform data in Snowflake via dbt
- 📦 Unload data from Snowflake to external systems
- 🔁 Reverse ETL: Send data from LakehouseOut to other systems

📅 Recommended: **Daily**  
⏱️ Max frequency: **Hourly**

> ⚡**Near Real-Time Mode**  
> Available since **Q3 2025**, see [documentation](./dbt/user_guide/near_real_time.md).

---

## 🧱 Architecture Overview

### EL / DLT Components

📊  
![EL Framework Architecture](./el/images/el_archi_simple.png)

Learn more in the [architecture design doc](./dbt/framework_dev/dpm_achitecture.md)

---

### DBT Components

🧰  
![DBT Framework Overview](./dbt/images/dbt_framework_tech_overview.png)

Full details in the [architecture design doc](./dbt/framework_dev/dpm_achitecture.md)

---
