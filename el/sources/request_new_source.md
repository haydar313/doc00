
# 📬 Requesting a New Source or Destination in EL Framework

The EL Framework is built to be **modular and extensible**, making it easy to support new sources and destinations as data needs evolve.

This document outlines the process and information required to request a new **source** (for data extraction) or **destination** (for reverse ETL).

---

## 🆕 Requesting a New Source

### ✅ Prerequisites

Before submitting a request, make sure:

- The source can be accessed using **Python libraries or APIs**.
- It is **not already supported** by EL Framework — see [Supported Sources](./summary.md).
- Optionally, check [dlt-hub verified sources](https://github.com/dlt-hub/verified-sources) — these are easier to integrate.

---

### 📝 Information to Provide

To help the Framework team evaluate and implement your request, please include the following:

| Field | Description |
|-------|-------------|
| **Source Type** | What kind of source (e.g., `zendesk`, `custom_http_api`, `oracle_cloud`, etc.) |
| **Description** | What it is and what kind of data it holds |
| **Source Documentation** | Link to official API/docs (if available) |
| **Use Case** | Why this source is needed and what business problem it solves |
| **Data Volume** | Expected volume/frequency of data extracted |
| **Incremental Load** | Does the source support incremental extraction? |
| **Expected Configuration** | Required parameters (host, port, API keys, tokens, pagination settings, etc.) |
| **Working Python Code** (if available) | A script or snippet that successfully extracts data from the source |
| **Additional Info** | Anything else useful for implementation (authentication caveats, SDK limitations, etc.) |

!!! tip "Python Code Helps"
    Providing working code speeds up implementation and reduces ambiguity. It’s the single most helpful asset for your request.

---

## 📤 Requesting a New Destination

New destinations are typically used in **Reverse ETL** scenarios, where data flows **from LakehouseOut** into a target system (e.g., SharePoint, another database, API, etc.).

The process is similar to requesting a new source.

### 📝 Information to Provide

| Field | Description |
|-------|-------------|
| **Destination Type** | e.g., `snowflake`, `sap`, `custom_rest_api`, etc. |
| **Description** | Target system and its purpose |
| **Destination Documentation** | API or SDK reference (if applicable) |
| **Use Case** | What you're sending, and why |
| **Data Volume** | Expected load size/frequency |
| **Incremental Support** | Can the destination consume data incrementally? |
| **Expected Configuration** | Credentials, endpoints, write behavior, file format, etc. |
| **Working Python Code** (if available) | A snippet that uploads/pushes data to the destination |
| **Additional Info** | Any specific constraints or considerations |

!!! tip "Based on DLT"
    EL Framework uses [DLT custom destinations](https://dlthub.com/docs/dlt-ecosystem/destinations/destination) behind the scenes. If you're already using DLT to send data to your destination, you're halfway there.

!!! warning "Source Must Be LakehouseOut"
    Destinations are only supported for Reverse ETL use cases. If you're sending data that **did not originate from LakehouseOut**, it won’t be supported by EL Framework.

---

## ⏱️ Delivery Timeline

The timeline depends on the **complexity** of the source/destination and the **availability** of the Framework team.

### 🗓️ Estimated Timeframe

| Step | Duration |
|------|----------|
| Initial version in `stage` | ~2 weeks (if sample code is provided) |
| Production rollout | After testing/validation in stage |
| Complex implementations | Up to 4 weeks (or more depending on coordination needs) |

!!! note "Stage First"
    All new sources/destinations will be delivered in the `stage` environment first for testing. Once validated, they’ll be promoted to `prod`.

## 📢 Where Request New Source / Destination

The best place to request for a new Source or Destination is the ELT Framework teams channel, directly in [New Feature requests](https://teams.microsoft.com/l/channel/19%3A9daf32e4322242f58d558e3274668438%40thread.tacv2/New%20Feature%20requests?groupId=1039de14-feb0-4a00-b543-be1e5110789a&tenantId=d852d5cd-724c-4128-8812-ffa5db3f8507).

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../../elt_introduction.md).
- [EL Introduction](../introduction.md) — how Extract-and-Load works
- [Config YML file explained](../yaml_config_file_explained.md) — how every source is configured
- [Supported sources — Summary](./summary.md) — the full connector list
