# 🟦 SAP Source

!!! info "Available from el-fmk 1.1.0"
    The `sap` source was introduced in **el-fmk 1.1.0**.

!!! warning "Requires the SAP runtime image"
    This source links against SAP's proprietary **NetWeaver RFC SDK** via [PyRFC](https://sap.github.io/PyRFC/), so it runs **only on the SAP-enabled image** (`el_fmk_version: <version>-sap`, built from el-fmk's `Dockerfile.sap`). The base image has neither PyRFC nor the SDK.

The `sap` source extracts SAP tables over the **classic RFC protocol** using the generic `RFC_READ_TABLE` function module. Each configured table becomes its own destination table.

!!! danger "Limited to small tables, lab usage only"
    The `sap` source is intended for **small tables** and for **lab usage only**. `RFC_READ_TABLE` reads full tables without pagination or incremental loading, so it does not scale to large tables and should not be relied on for production workloads.


---

## 🔐 Credentials

Define your connection under the `sap.credentials` section. Every value is plain config except the **password**, which must be supplied via a `{{ }}` secret placeholder resolved from the platform secret store at runtime.

| Field      | Type   | Required | Description                                                        |
|------------|--------|----------|--------------------------------------------------------------------|
| `ashost`   | string | ✅       | SAP application server host                                         |
| `sysnr`    | string | ✅       | System number — the RFC dispatcher port is `33<sysnr>`             |
| `client`   | string | ✅       | SAP client / mandant (the tenant inside the system, e.g. `100`)    |
| `user`     | string | ✅       | Technical RFC user                                                  |
| `password` | string | ✅       | RFC password — store as a secret (`{{ }}` placeholder)             |
| `lang`     | string | ❌       | Logon language. Default: `EN`                                       |

---

## 📄 `resource_name`: `sap_table`

Each entry in the `sap_table` list defines one SAP table to extract.

### 📋 Table Config Parameters

| Attribute         | Type     | Required | Default          | Description                                                                 |
|-------------------|----------|----------|------------------|-----------------------------------------------------------------------------|
| `table_name`      | string   | ✅       |                  | SAP table name, e.g. `T000`, `MARA`                                          |
| `rowcount`        | integer  | ❌       | `0`              | Max rows to read (`0` = no limit)                                            |
| `fields`          | list     | ❌       | all columns      | Column selection — read only these columns                                  |
| `options`         | list     | ❌       |                  | `WHERE` clauses (ANDed by SAP), e.g. `["ERSDA >= '20240101'"]`              |
| `delimiter`       | string   | ❌       | `\|`             | Single-character delimiter used to slice the row strings                     |
| `function_module` | string   | ❌       | `RFC_READ_TABLE` | RFC function module to read with (see *Wide tables* below)                   |
| `is_incremental`  | boolean  | ❌       | `false`          | Used by dbt_gen to set `copyinto_mode`. RFC reads are full-refresh by default |

---

## 📦 Example Configuration

```yaml title="el/sap.yml"
auto_compile_prod_from_stage_target: false

stage:
  sources:
    sap:
      credentials:
        ashost: "{{EL-RNA-STG--SAP-HOST}}"
        sysnr: "01"          # RFC port = 33<sysnr>
        client: "100"        # client / mandant
        user: "{{EL-RNA-STG--SAP-USER}}"
        password: "{{EL-RNA-STG--SAP-PASSWORD}}"
        lang: EN
      sap_table:
        - table_name: T000   # client/mandant table — exists on every ABAP system
          rowcount: 100
        - table_name: MARA   # selected columns with a WHERE clause, full table
          rowcount: 0
          fields: [MATNR, MTART, ERSDA]
          options: ["MTART = 'FERT'"]

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: na
      application_data_source_code: sap
      business_domain_code: ict
      schema_contract: add_new_column
```

In Airflow, run the task on the SAP image variant and point it at this config:

```yaml title="airflow/sap.yml"
dags:
  - dag_name: dbt_sap
    cron: 0 4 * * *
    is_active_for_prod: false
    el_fmk_version: <version>-sap   # must be the SAP image variant

    tasks:
      - task_name: sap_tables
        command_type: el run
        config_yml_path: el/sap.yml
        source_type: sap
        resource_name: sap_table
```

Each table runs as its own Airflow task via `table_index`.

---

## 🔌 How It Works

1. The task connects to the SAP application server over classic RFC (port `33<sysnr>`).
2. For each table it calls `RFC_READ_TABLE` (or the configured `function_module`), passing the column selection (`fields`) and `WHERE` clauses (`options`) so SAP filters **server-side**.
3. The rows come back as delimited strings plus a field catalog; the source slices them into columns and builds a typed [pyarrow](https://arrow.apache.org/) table, which is yielded to dlt (faster normalize/load than per-row records).
4. Each table is loaded to its own destination table named after the (lowercased) table.

---

## 🔢 Output Typing

Column types are derived from the `RFC_READ_TABLE` field catalog:

- ABAP date (`DATS`) → `date` (SAP `00000000` / blanks become `null`)
- ABAP integers → `bigint` (SAP trailing-minus sign handled, e.g. `7-` → `-7`)
- everything else → `string`

Numeric and packed-decimal columns are intentionally kept as **strings**: their RFC text form carries leading zeros, a trailing sign, and a system-dependent decimal separator. Cast them downstream (dbt / Snowflake) where the format is known.

---

## 📏 Wide Tables (the 512-byte limit)

`RFC_READ_TABLE` returns each row in a `CHAR(512)` work area, so the **combined width of the selected columns must stay under 512 bytes per row** — exceeding it raises `DATA_BUFFER_EXCEEDED`. Two ways around it:

- **List only the columns you need** via `fields` to narrow the row.
- **Set `function_module`** to an interface-compatible variant with a wider work area, e.g. `RFC_READ_TABLE2`, `BBP_RFC_READ_TABLE`, or a custom Z-function module. Availability and exact width are FM- and release-specific — confirm the FM exists on your target system.

---

## 🔒 Network & Security

!!! warning "Corporate network only"
    Classic RFC is **not exposed to the public internet** — the task must reach the SAP host on the dispatcher port `33<sysnr>` from inside the LAN/VPN.

- `RFC_READ_TABLE` reads tables under SAP's table-authorization checks (`S_TABU_*`); grant the RFC user least privilege.
- Classic RFC is **unencrypted by default**; use SNC where required by your security policy.
- The password belongs in the platform secret store (`{{ }}` placeholder), never committed or baked into an image.

---

## ⏭️ Not Yet Supported

- **Incremental / delta loading** — reads are full-refresh today. (Planned: a cursor column pushed into `options` as a server-side `WHERE`.)
- **Change data capture / deletes** — `RFC_READ_TABLE` has no CDC; this requires SAP's ODP/ODQ framework.

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../../elt_introduction.md).
- [EL Introduction](../introduction.md) — how Extract-and-Load works
- [Config YML file explained](../yaml_config_file_explained.md) — how every source is configured
- [Supported sources — Summary](./summary.md) — the full connector list
- [Schema and data contracts](../schema_contract.md) — control schema drift
