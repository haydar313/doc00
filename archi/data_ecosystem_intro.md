
This document provides an overview of the data ecosystem in Stellantis corporate lakehouse. The goal of this document is to provide a high-level understanding of the data ecosystem and the data flow in the lakehouse.


## 🏛️ Corporate Lakehouse architecture

Snowflake is the central data platform in the Stellantis corporate lakehouse. It is used for storing and processing data from various sources. Then used by other platforms like Databricks, Power BI, and Foundry for data analysis, visualization, and machine learning.

![image](corporate_lakehouse_architecture.png)

!!! note "Multiple Snowflake accounts & cloud providers"
    The corporate lakehouse operates **multiple Snowflake accounts**, each hosted on either **Azure** or **AWS** depending on the region.

    The cloud storage layers associated with each account follow the **same cloud provider** as the Snowflake account (Azure ADLS Gen2 for Azure-hosted accounts, AWS S3 for AWS-hosted accounts):

    - The **landing zone** (used for data ingestion) 
    - The **export/outbound zone** (used for data delivery to applications) 



## 📥 Data ingestion into Snowflake

### 🔌 Direct connections

Direct connections are the connections that are established between the source system and Snowflake. Without passing through any intermediate landing zone.

#### ❄️ From other snowflake accounts

For data from other snowflake accounts (SFS/MAS/F2M/LPM/ARA/C1ST/RNA/..), we use [Snowflake DataSharing](https://docs.snowflake.com/en/user-guide/data-sharing-intro) to ingest data into the corporate lakehouse [(snowflake global)](https://app.snowflake.com/north-europe.azure/rr67688/#/data/databases).
This datasharing is configured at infrastructure level, and not by different projects.

#### ☁️ From SAAS applications

For data from SAAS applications like Salesforce, ServiceNow, TreasureData, etc., we use specific connectors to directly ingest data into Snowflake. Those connectors are configured as well at infrastructure level, not by different projects.

#### 📡 From Kafka

For real-time data ingestion, we use Kafka to ingest data into Snowflake thanks to [Snowpipe Streaming](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-streaming-overview). Kafka is used to ingest data from various sources like IoT devices.

- The configuration of the Kafka topics (how it load data from its source) is done by the project team.
- The configuration of the Snowpipe Streaming is done by the data infrastructure team.

### 🛬 Landing zone (Cloud storage)

Landingzone is used to ingest data from sources that do not have a direct connection to Snowflake. The data is first landed into the landing zone as files and then being processed and loaded into Snowflake.

The extraction of data from the source system and load it into loadingzone is done by the project team using [EL Framework build on top of DLT](./development_guidelines/el/introduction.md).

The data in landing zone is temporary and is deleted after it is being processed (moved to raw layer).

To know more about the landing zone, please refer to the [landing zone documentation](../../data_modeling/01_data_model_development_guidelines/22_corporate_architectural_design.md#landing-zone).

### 🗃️ Raw layer (Cloud storage)

The raw layer is used to store the data as it is load from the source system. The data is stored in the raw layer in its original format. 
The data in raw layer is archived after it is being loaded into Snowflake.

To know more about the raw layer, please refer to the [Raw layer documentation](../../data_modeling/01_data_model_development_guidelines/22_corporate_architectural_design.md#raw-data-layer).

### 📤 Load from cloud storage into Snowflake

The movement of files from landingzone to raw layer and then to snowflake is done by the [DBT Framework](../../development_guidelines/elt_introduction.md) using snowflake [COPY INTO](https://docs.snowflake.com/en/sql-reference/sql/copy-into-table.html) command.


## ⚙️ Data processing in Snowflake

The data processing in snowflake between different layers is done by the [DBT Framework](../../development_guidelines/elt_introduction.md).

### 📊 Snowflake layers

Snowflake databases are organized in different layers. Each layer is used for a specific purpose.

#### 📋 Standard layer

Standard layer is used to load the data from raw layer, no data transformation for all the data in the standard layer, including the naming convention, which is inherited from the one declared inside the files of data extracted form the source system.

To know more about the standard layer, please refer to the [Standard layer documentation](../../data_modeling/01_data_model_development_guidelines/22_corporate_architectural_design.md#standard-layer).


#### 🎯 Target layer

Target layer is used to convergence naming convention, harmonize data across different regions, and apply data convergence rules. The data in the target layer is offten used by Palantir Foundry, DataBricks.

To know more about the target layer, please refer to the [Target layer documentation](../../data_modeling/01_data_model_development_guidelines/22_corporate_architectural_design.md#target-layer).


#### 💼 Business layer

Business layer is used to create business views on top of the target layer, implementing the [star schema](https://en.wikipedia.org/wiki/Star_schema), including computation of measures, indicators and kpis. The business views are offten used by Power BI for data visualization.

To know more about the business layer, please refer to the [Business layer documentation](../../data_modeling/01_data_model_development_guidelines/22_corporate_architectural_design.md#business-layer).


## 🔄 ELT framework

As mentioned above, the ELT framework is used to extract data from the source system, load it into the landing zone, and then load it into Snowflake. Learn more about the ELT framework [here](../../development_guidelines/elt_introduction.md).

## 🤖 Stell.AI

Stell.AI is the machine learning platform in the Stellantis corporate lakehouse. It is mainly based on databricks and is used for building and deploying machine learning models. Learn more about Stell.AI [here](../../development_guidelines/databricks/ml_dev_guidelines.md).

## 🏭 Foundry

The development guideline of Foundry is hosted inside the Foundry platform. Not in this documentation site. You can find below some useful links below to know more about Foundry.

!!! tip "What is Foundry"
    [What is Foundry](https://shiftup.sharepoint.com/sites/foundry930/#what-is-foundry)

    [Foundry Platform Overview](https://bole.palantirfoundry.fr/workspace/preview-app/ri.blobster.main.pdf.a1336dcc-2c51-49fb-b3e0-5fa43e00d3ea)

## 📊 Power BI

Power BI is the data visualization platform in the Stellantis corporate lakehouse. It is used to create dashboards and reports on top of the data in Snowflake.

Learn more about PowerBI in [PowerBI Sharepoint Documents](https://shiftup.sharepoint.com/sites/microsoftpowerbi/Documents%20partages/Forms/AllItems.aspx)

Engage with the Power BI community in [VivaEngage](https://engage.cloud.microsoft/main/groups/eyJfdHlwZSI6Ikdyb3VwIiwiaWQiOiI5NjExMzQ4In0/all)

## 🌐 External Applications Access to Snowflake Data

External applications (e.g. web app) that need to consume data stored in Snowflake have two main options depending on their use case, data volume, and integration constraints.

### Option 1 — File-based Export

Data is exported from Snowflake to the **outbound zone** (lakehouseout), and then delivered to the application either:

- **As a file** (CSV, Parquet, JSON, etc.), **pushing** directly from the outbound zone to application cloud storage.
- **Via API**, **pushing** the file(or content) from the outbound zone to an API endpoint exposed by the application.

See [el out](../../development_guidelines/el/sources/el_out.md) for more details on how to set up this export pipeline.

This approach decouples the External Application from Snowflake and is suited for batch use cases where near-real-time access is not required.

### Option 2 — Direct Snowflake Access

A **dedicated technical account** is provisioned for the application in Snowflake, with dedicated permissions. The application queries Snowflake tables directly using this account.

!!! note "Read-only access"
    Option 2 grants **read-only** access. The dedicated role is scoped with `SELECT`-only privileges on the requested tables — the application cannot insert, update, or delete data in Snowflake.

Once the Data Infrastructure team accepts the request, they will provision the following resources:

- A **dedicated technical account** — a service account exclusively for the application, configured with **keypair authentication** for secure, passwordless connection.
- A **dedicated warehouse** — a compute resource sized and reserved for the application's query workload.
- A **dedicated role** — scoped with the minimum permissions required to access only the requested tables (least-privilege principle).

This approach is suited for applications that need to run ad-hoc or parameterized queries directly against Snowflake, especially when the number of tables involved is small and the query patterns are well-defined.

!!! warning "Internal apps only"
    Option 2 is reserved for **Stellantis internal applications** hosted on **Azure** or **AWS**. External or third-party applications must use Option 1 (file-based export).

### Choosing Between the Two Options

| Criteria | Option 1 — File-based Export | Option 2 — Direct Snowflake Access |
| --- | --- | --- |
| **Access pattern** | Batch / scheduled | On-demand / interactive |
| **Number of tables** | Many or large datasets | Few tables, limited scope |
| **Latency** | Higher (export delay) | Lower (direct query) |
| **Infrastructure dependency** | Outbound zone + Application API or cloud storage | Snowflake account + network access |
| **Security model** | Decoupled — no direct DB access | Direct DB access via keypair + custom role (**read-only**) |
| **Complexity** | Higher setup (export pipeline + delivery) | Lower setup (account + role provisioning) |
| **Recommended when** | Large data volumes, many consumers, or app cannot connect to Snowflake directly | Small scope, app can connect to Snowflake, low latency needed |

To provision a direct Snowflake technical account (Option 2), open a request to the **Data Infrastructure team** at [lakehouseinfra@stellantis.com](mailto:lakehouseinfra@stellantis.com) with the following information:

- Application name and project context
- Snowflake tables / databases to be accessed (schema + table names)
- Expected query patterns (read-only, frequency, data volume)
- Responsible contact person on the application side

---

