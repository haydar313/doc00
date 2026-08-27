
# ✅ Supported Sources in EL Framework

This section lists the **supported `source_type` and `resource_name` combinations** for EL tasks. Click the source name to learn how to configure it.

📁 [View Example Configs](https://github.psa-cloud.com/lhs19/snowflake-dbt-el_framework_test/tree/stage/el)

---

## 📚 Source Compatibility Matrix

| `source_type`     | `resource_name`                                 | Docs |
|-------------------|--------------------------------------------------|------|
| `azure_table`     | `azure_table_full_mode`                         | [🔗](azure_table.md) |
| `filesystem`      | `parse_files`                                   | [🔗](filesystem.md) |
| `filesystem`      | `copy_files`                                    | [🔗](filesystem.md) |
| `foundry`         | `foundry_dataset_last_transaction`              | [🔗](foundry.md) |
| `rest_api`        | `generic_rest_api`                              | [🔗](rest_api.md) |
| `rest_api`        | `rest_api_with_incremental_cursor_complete`     | [🔗](rest_api.md) |
| `sharepoint`      | `sharepoint_files`                              | [🔗](sharepoint.md#resource_name-sharepoint_files) |
| `sharepoint`      | `sharepoint_list`                               | [🔗](sharepoint.md#resource_name-sharepoint_list) |
| `sharepoint`      | `sharepoint_copy_files`                         | [🔗](sharepoint.md#️-resource_name-sharepoint_copy_files) |
| `rabbitmq`        | `mqtt_topic`                                    | [🔗](rabbitmq.md) |
| `ibm_mq`          | `ibm_mq_queue`                                  | [🔗](ibm_mq.md) |
| `sap` ⚠️          | `sap_table`                                     | [🔗](sap.md) |
| `sql_database`    | `sql_tables`                                    | [🔗](sql_database.md) |
| `unstructured`    | `ingest_documents`                              | [🔗](unstructured.md) |

---

## 🔍 Source Highlights

### 🟦 Azure Table

- Extract full data from Azure Table Storage.
- No incremental support yet.
  
📘 See [Azure Table](azure_table.md)

---

### 📂 Filesystem

- Load from **SFTP**, **S3**, or **Azure Blob**.
- Supports:
  - `parse_files`: Parses files directly.
  - `copy_files`: Copies files across cloud buckets or platforms.

📘 See [Filesystem](filesystem.md)

---

### 🧪 Foundry (⚠️ For Lab Use Only)

- Use Palantir Foundry API to extract data from snapshot datasets.
  
📘 See [Foundry](foundry.md)

---

### 🌐 REST API

- Extract from any RESTful API using:

  - `generic_rest_api`: Direct wrapper of dlt REST API source.
  - `rest_api_with_incremental_cursor_complete`: Supports cursor + completion logic.

📘 See [REST API](rest_api.md)

---

### 📄 SharePoint

- Extract files from folders or sub-sites.
- Archive supported post-load.
  
📘 See [SharePoint](sharepoint.md)

---

### 🐇 RabbitMQ / MQTT

!!! info "Available from el-fmk 1.0.1"

- Subscribe to MQTT topics on RabbitMQ (or any MQTT broker).
- Collects messages for a configurable duration per topic.
- TLS auto-enabled for ports `8883` / `8084`.

📘 See [RabbitMQ / MQTT](rabbitmq.md)

---

### 📨 IBM MQ (MQ Series)

!!! info "Available from el-fmk 1.1.0"

- Consume messages from IBM MQ **point-to-point queues** (MES / shopfloor events, XML integration payloads).
- `manual` ack (default) commits under an MQ syncpoint **only after the load succeeds** (at-least-once); `auto` removes on get (at-most-once).
- `xml` / `json` / `binary` payloads; per-run `max_messages` + `job_timeout_sec`.
- Requires the IBM MQ client libraries at runtime (optional `ibm_mq` extra).

📘 See [IBM MQ (MQ Series)](ibm_mq.md)

---

### 🟦 SAP (⚠️ Pre-release Only)

!!! info "Available from el-fmk 1.1.0"

- Extracts SAP tables over the classic RFC protocol via `RFC_READ_TABLE`.
- Requires the SAP-enabled image variant (`el_fmk_version: <version>-sap`).
- Full-refresh only today; no incremental / CDC yet.

📘 See [SAP](sap.md)

---

### 🧱 SQL Database (🚀 Fully Optimized)

- **Primary source** with advanced parallelism.
- Full & incremental support.
- Compatible with all [SQLAlchemy dialects](https://docs.sqlalchemy.org/en/20/dialects/), including:

  * PostgreSQL
  * MySQL
  * Oracle (including Oracle ≤ 11.2)
  * MSSQL
  * IBM DB2
  * BigQuery
  * Redshift
  * Snowflake
  * Databricks (service-principal auth)

📘 See [SQL Database](sql_database.md)

---

### 🧠 Unstructured (DRAFT, Under Review)

- Parses documents with Docling and transforms them into retrieval-ready chunks.
- Intended for technical documentation, knowledge bases, PDFs, office files, HTML, and markdown.
- Supports local folders and cloud/object storage discovery via filesystem-style file selection.

📘 See [Unstructured](unstructured.md)

---

### 🛠️ Custom Source

You can also develop a custom source if necessary.

📘 See [Custom Source](custom_source.md)

---

## 🙋 Requesting a New Source

Need something that's not yet supported?

🔧 See [How to Request a New Source](request_new_source.md)

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../../elt_introduction.md).
- [EL Introduction](../introduction.md) — how Extract-and-Load works
- [Config YML file explained](../yaml_config_file_explained.md) — how every source is configured
