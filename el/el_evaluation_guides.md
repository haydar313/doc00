
## ✅ EL Framework Evaluation Guide

This guide provides clear criteria for evaluating whether the **EL Framework** is suitable for your project. It supports decision-making during the **scoping phase** by outlining the integration options, feasibility checks, and required technical information.

---

## 📌 Integration Options

Depending on the source system and project constraints, there are **three main options** for integrating data into Snowflake:

1. **🔌 Infrastructure-Managed Connectors**  
   Data ingestion is handled by shared services (e.g., **Treasure Data**, etc.). No EL pipeline is needed at the project level.

2. **🚀 EL Framework – Direct Connect (Recommended)**  
   Preferred method when no Infra-managed connectors are available. The EL Framework connects directly to the source system.

3. **📦 EL Framework – Transition Storage**  
   Used when a direct connection to the source system is not possible. Data is first exported to intermediate storage (e.g., S3, Blob), then loaded into Snowflake.

🗺️ **Evaluation Workflow**  
The diagram below illustrates how to decide which integration method is right for your project:

![image](./images/el_overall_guideline.png)

---

## 🔍 Source System Assessment

Understanding the **source system's characteristics** is key to choosing the right EL approach. Below are evaluation guidelines by source type:

---

### 🗄️ SQL Database

Evaluate the following:

- **Database Type**  
  Supported: PostgreSQL, Oracle, SQL Server, MySQL, DB2, BigQuery, and more. See [SQL Database source](./sources/sql_database.md) for full list.

- **Deployment Mode**  
  On-premise sources may require additional setup (e.g., VPN, bastion host). See [On-prem database](./sources/on_prem_database.md).

- **Connection Details**  
  Host, port, credentials. A **read-only** user is recommended.

- **Authentication**  
  Prefer key pair authentication over passwords for security.

- **Encryption**  
  Use SSL/TLS when supported by the source.

- **Data Volume**  
  Helps determine batch size, chunking logic, and overall pipeline strategy.

🔗 More info: [SQL Database source](./sources/sql_database.md)

---

### 🌐 REST API

Evaluate the following:

- **API Type**  
  EL Framework currently supports **REST APIs**.

- **Authentication**  
  Compatible with Basic, Bearer, API Key, OAuth2, and Certificate-based auth.

- **Deployment**  
  On-prem APIs may require additional networking setup.

- **Documentation Availability**  
  Essential for understanding endpoints, query structure, and pagination.

- **Rate Limits**  
  Should be known upfront to avoid throttling issues.

- **Data Volume**  
  Helps shape your pagination and retry logic.

🔗 More info: [REST API source](./sources/rest_api.md)

---

### 🧾 SharePoint

Evaluate the following:

- **File Types**  
  Supported: Excel, CSV, and similar flat file formats.

- **File Size**  
  Large Excel files can impact parsing performance and memory usage.

- **Data Volume**  
  Helps design batch strategies or incremental pulls.

🔗 More info: [SharePoint source](./sources/sharepoint.md)

---

### 📂 SFTP / S3 / Azure Blob

Evaluate the following:

- **Storage Platform**  
  Determine whether the AWS account S3 belongs to is standalone or on-prem extension mode.

- **File Format**  
  Supported: CSV, Parquet, JSON, etc.

- **Data Volume**  
  Drives how often files are picked up and processed.

🔗 More info: [File storage source](./sources/filesystem.md)

---
