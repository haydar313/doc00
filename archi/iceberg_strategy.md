# 🧊 Open Table Format Strategy - Apache Iceberg (draft)

## ❓ Why Iceberg?

Today, data is often **duplicated across platforms** (Snowflake, Databricks, Foundry) to serve different consumers. This duplication increases storage costs, creates data freshness issues, and adds operational complexity.

**Apache Iceberg** is an open table format that decouples **storage** from **compute**. By adopting Iceberg, we enable multiple platforms to read the same data directly from cloud storage — **without copying it**.

```mermaid
graph LR
    subgraph Storage["Cloud Storage (BYOB)"]
        ICE["Iceberg Tables<br/>(Parquet + Metadata)"]
    end
    SF["Snowflake"] -->|read / write| ICE
    DBX["Databricks"] -->|read / write| ICE
    FDR["Foundry"] -->|read / write| ICE
```

## 📐 Key Principles

| Principle | Decision |
|-----------|----------|
| **Storage model** | BYOB — Bring Your Own Buckets. Each producer stores Iceberg data in their own cloud storage account |
| **Security model** | Unified at the **storage level** across all platforms (IAM / RBAC on buckets) |
| **Catalog** | Each producer uses **its own catalog** — no central technical catalog |
| **Preferred catalog type** | **REST catalog** (open standard, engine-agnostic) |
| **Sharing model** | **Point-to-point** — each consumer platform connects directly to the producer's catalog/storage |

## 🏗️ Architecture Overview

The diagram below illustrates the point-to-point sharing approach:

```mermaid
graph TB
    subgraph Producer A - Snowflake
        CAT_SF["Snowflake Catalog<br/>(Snowflake-managed)"]
        STOR_SF["Cloud Storage<br/>(Snowflake BYOB)"]
        CAT_SF --- STOR_SF
    end

    subgraph Producer B - Databricks
        CAT_DBX["Unity Catalog<br/>(REST)"]
        STOR_DBX["Cloud Storage<br/>(Databricks BYOB)"]
        CAT_DBX --- STOR_DBX
    end

    subgraph Producer C - Foundry
        CAT_FDR["Foundry Catalog"]
        STOR_FDR["Cloud Storage<br/>(Foundry BYOB)"]
        CAT_FDR --- STOR_FDR
    end

    DBX_R["Databricks<br/>(reader)"] -.->|point-to-point| CAT_SF
    FDR_R["Foundry<br/>(reader)"] -.->|point-to-point| CAT_SF

    SF_R["Snowflake<br/>(reader)"] -.->|point-to-point| CAT_DBX
    FDR_R2["Foundry<br/>(reader)"] -.->|point-to-point| CAT_DBX

    SF_R2["Snowflake<br/>(reader)"] -.->|point-to-point| CAT_FDR
    DBX_R2["Databricks<br/>(reader)"] -.->|point-to-point| CAT_FDR
```

### 🪣 BYOB — Bring Your Own Buckets

Each platform manages its own cloud storage (e.g., Azure ADLS Gen2, AWS S3). The Iceberg producer writes Parquet data files and metadata into buckets it owns. Consumers access these buckets through **storage-level permissions** (cloud IAM / RBAC), ensuring a **unified security model** regardless of which engine reads the data.

### 🔗 Point-to-Point Sharing (No Central Catalog)

There is **no central technical catalog**. Each producer exposes its Iceberg tables through its own catalog, and each consumer connects directly to that catalog. This keeps the architecture simple and avoids creating a single point of failure or governance bottleneck.

### 📡 REST Catalog Preference

We prefer the **REST catalog** standard where available. REST catalog provides an engine-agnostic, HTTP-based interface for discovering and accessing Iceberg tables. This aligns with the open ecosystem approach and simplifies cross-platform integration.

## 🖥️ Platform Capabilities

### ✅ Create & Read Summary

| Platform | Create Iceberg Tables | Read Iceberg Tables | Catalog Used | Status |
|----------|:--------------------:|:-------------------:|--------------|--------|
| **Snowflake** | ✅ | ✅ | Snowflake-managed | ✅ Available — see [implementation guide](../../development_guidelines/dbt/user_guide/iceberg.md) |
| **Databricks** | ✅ | ✅ | Unity Catalog (REST) | 🚧 Coming soon |
| **Foundry** | ❓ To be tested | ❓ To be tested | Foundry Catalog | 🚧 Coming soon |

### 🔄 Cross-Platform Read Matrix

This table shows which platform can **read** Iceberg tables **produced by** another platform:

| Producer ➡️ / Reader ⬇️ | Snowflake tables | Databricks tables | Foundry tables |
|----------------------------------------------|:----------------:|:-----------------:|:--------------:|
| **Snowflake** | Native access | ✅ via external catalog | ✅ via external catalog |
| **Databricks** | ✅ via REST / storage | Native access | ✅ via REST / storage |
| **Foundry** | ❓ To be tested | ❓ To be tested | ❓ To be tested |

!!! info "All cross-platform reads go through storage-level security"
    Regardless of which platform reads the data, access is controlled at the **storage level** (cloud IAM / RBAC). This ensures a consistent and unified security model.

## 🔒 Security Model

Since Iceberg tables are stored as open Parquet files on cloud storage, **query-time security policies** (e.g., Snowflake masking policies) **cannot be enforced** when data is read by another engine.

Therefore:

- **Storage-level security** is the single source of access control (cloud IAM / RBAC)
- **Column/row-level masking** is **not available** on Iceberg tables across platforms
- Iceberg tables should only contain data that **all authorized consumers are allowed to see in full**
- Sensitive data requiring masking should remain in **native platform tables**

!!! warning "Cross-region / cross-cloud data sharing"
    Sharing Iceberg tables **across different cloud regions or cloud providers** (e.g., Azure West Europe to Azure East US, or Azure to AWS) introduces additional challenges around latency, egress costs, data residency, and network connectivity. These scenarios **must be studied case by case** with the **Solution Architecture team** before implementation.

## 📘 Implementation Guides

| Platform | Guide | Description |
|----------|-------|-------------|
| Snowflake | [Iceberg Table Support](../../development_guidelines/dbt/user_guide/iceberg.md) | How to create Snowflake-managed Iceberg tables using dbt-fmk |
| Databricks | Coming soon | How to create and consume Iceberg tables in Databricks |
| Foundry | Coming soon | How to create and consume Iceberg tables in Foundry |
