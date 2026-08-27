
## 🌐 Stellantis Airflow Architecture

![airflow-archi-stellantis](./img/airflow_archi_stellantis.drawio.png)

---

## ☁️ Airflow Instances

### 🌍 Airflow Global

Global Airflow environments are hosted in Azure and include:

- [Airflow Lab](https://airflow-datalab.bigdata.stla-azutest.net) *(Airflow 2)*
- [Airflow Stage](https://airflow3-stage.bigdata.stla-azutest.net) *(Airflow 3)*
- [Airflow Production](https://airflow3.bigdata.stla-azu.net) *(Airflow 3)*

Access to these instances is controlled based on your Lakehouse role:

| Role     | Access Level       |
|----------|--------------------|
| `DTSANA` | Lab instance        |
| `ITDEV`  | Stage instance      |
| `ITOPS`  | Production instance |

!!! note "Domain-based DAG access"
    DAG visibility and access are restricted by business domain using the `owner` field defined in each DAG.

---

### 🇺🇸 Airflow North America (NA)

Dedicated Airflow instances for Snowflake and Databricks in the NA region:

- **Data Engineering**
  - [Airflow Lab - DE](https://airflow3-dpm-d-001.lakehouse.stla-aws.private) *(dags S3 bucket: s3-airflow3-dpm-d-001)*
  - [Airflow Stage - DE](https://airflow3-dpm-s-001.lakehouse.stla-aws.private) *(dags S3 bucket: s3-airflow3-dpm-s-001)*
  - [Airflow Prod - DE](https://airflow3-dpm-p-001.lakehouse.stla-aws.private) *(dags S3 bucket: s3-airflow3-dpm-p-001)*

- **Machine Learning**
  - [Airflow Lab - ML](https://airflow-datalab.lakehouse.stla-aws.private) *((dags S3 bucket: ?)*
  - [Airflow Stage - ML](https://airflow-stage.lakehouse.stla-aws.private) *(dags S3 bucket: s3-airflow-stage-dags-9212-s-001)*
  - [Airflow Prod - ML](https://airflow-prod.lakehouse.stla-aws.private) *(dags S3 bucket: s3-airflow-prod-dags-9212-p-001)*

---

### 🌎 Airflow CDP (NA)

Airflow instances dedicated to the CDP platform (AWS):

- [Airflow Stage - CDP](https://airflow3-cdp-s-001.lakehouse.stla-aws.private/) *(dags S3 bucket: s3-airflow3-cdp-s-001)*
- [Airflow Prod - CDP](https://airflow3-cdp-p-001.lakehouse.stla-aws.private/) *(dags S3 bucket: s3-airflow3-cdp-p-001)*

!!! note "No Lab instance for CDP"
    CDP has no Lab Airflow instance — only Stage and Prod.

---
### 🌎 Airflow South America (SA)

Airflow instances dedicated to Snowflake SA:

- [Airflow Lab - DE]() *(link to be added)*
- [Airflow Stage - DE]() *(link to be added)*
- [Airflow Prod - DE]() *(link to be added)*

---

### 🕸️ Airflow for AKS Webapp

Used for managing pipelines related to Kubernetes-deployed applications:

- [Airflow Stage](https://airflow.aks-cert.fcagroup.com/home)
- [Airflow Prod](https://airflow.aks.fcagroup.com/home)

---

## 🔌 Airflow Plugins

Custom plugins are developed and maintained by the Framework team and are deployed across **all Airflow instances**.

For implementation details, refer to:  
➡️ [Airflow Operators Factory](./airflow_operators_factory.md)

---
