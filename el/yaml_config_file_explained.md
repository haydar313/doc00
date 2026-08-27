
# 📄 EL YAML Config File Structure

The EL Framework uses a structured YAML configuration format tailored to support multiple source types, environments, and DLT behaviors. This configuration is registered and interpreted by the underlying DLT engine.

---

## 🧱 General Structure

Below is the generalized format of an EL YAML config file that works across various source types:

```yaml title="el/my_config.yml"
auto_compile_prod_from_stage_target: <true | false>
stage_to_prod_config_mapping: <mapping_list_of_dicts>

<target>:  # lab | stage | prod
  sources:
    <source_type>:
      credentials: <credentials_dict>
      credentials_expire_date: <ISO_date_string>
      resource_hint: <resource_hint_dict>
      <resource_name>: <resource_config_dict>

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      el_out_destination_bucket_url: <destination_bucket_url> # only for `el out`
      region_code: <region_code>
      application_data_source_code: <app_code>
      business_domain_code: <domain_code>
      confidentiality_tag: <conf_tag>
      schema_contract: <fail | add_new_column | sync_all_columns>
      write_disposition: <append | replace>
      table_format: <iceberg | ...>
      loader_file_format: <parquet | csv>

  # Other optional DLT native configs here...
```

---

## 🎯 `target`

Top-level environment key. Can be:

- `lab`
- `stage`
- `prod`

This allows you to define separate configurations for each environment.

---

## 🔁 `auto_compile_prod_from_stage_target`

A boolean flag to auto-generate the `prod` config based on the `stage` config.

If set to `true`, the following transformations occur:

- Environment variables containing `STG` will be rewritten as `PRD`
- Values in the config can be replaced using mappings defined in `stage_to_prod_config_mapping`

!!! tip "Why use this?"
    This avoids duplicating similar configs across environments and simplifies maintenance.

### ✅ Example:

```yaml hl_lines="1 2 3" title="el/mts2_sftp.yml"
auto_compile_prod_from_stage_target: True
stage_to_prod_config_mapping:
  - {"pattern": "mts2.preprod.inetpsa.com", "replacement": "mts2.inetpsa.com"}

stage:
  sources:
    filesystem:
      credentials:
        sftp_username: "{{EL-MFG-STG--TEST-MTS2-USERNAME}}"
        sftp_password: "{{EL-MFG-STG--TEST-MTS2-PASSWORD}}"

      copy_files:
        - table_name: test_mts2
          bucket_url: sftp://mts2.preprod.inetpsa.com/Inbox/
          file_pattern: "^CE_BIB_TRANSPORT.*[.]json.*"
          if_add_suffix: True

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
      schema_contract: add_new_column
      confidentiality_tag: c3
```

---

## 🔌 `sources`

The `sources` section defines everything related to the input data source.

### 🔸 `source_type`

Represents the connector or system type (e.g., `sql_database`, `sharepoint`, `rest_api`, etc.).  
See all options in [Supported Sources](../el/sources/summary.md), and [json schema reference](../json_schema/el_config_schema.json).

### 🔐 `credentials`

A dictionary containing all necessary connection parameters (e.g., host, username, password, API token, etc.).

### 📅 `credentials_expire_date`

Optional metadata indicating the expiration date of credentials.  
Logged in `DB_MONITORING` for proactive secret rotation tracking.

### 💡 `resource_hint`

A dictionary of schema or type hints for the resource.  
Useful for inferring schema or typing during extraction.  
See [Add Resource Hints](../el/dlt_advanced.md#add-resource-hints) for examples.

### 🗂️ `resource_name`

Each `source_type` has a defined resource name like `sql_tables`, `copy_files`, etc.  
Refer to the source-specific docs to understand valid values and required fields.

---

## 📤 `destination`

Defines where extracted data will be saved.  
See the [Destination Configuration Guide](destination.md) for full details.

Example (to filesystem):

```yaml title="el/my_config.yml"
destination:
  filesystem:
    layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
    bucket_url: "{{DLT_BUCKET_URL}}"
    region_code: ee
    application_data_source_code: el_test
    business_domain_code: ict
    schema_contract: add_new_column
    write_disposition: append
    # dataset_name: custom_dataset_name  # optional: overrides the default (el config file name)
```

---

## 🌍 Environment Variables

To include dynamic environment values, wrap them in `{{ }}`.

Example:
```yaml
sftp_password: "{{EL-MFG-STG--TEST-MTS2-PASSWORD}}"
```

These will be replaced at runtime by values from the environment or `.env` file.

---

## 🧪 DLT Native Configs

You can embed any [DLT native configurations](https://dlthub.com/docs/reference/performance) directly into your YAML to optimize performance and behavior.

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../elt_introduction.md).
- [EL Introduction](./introduction.md) — how Extract-and-Load works
- [Schema and data contracts](./schema_contract.md) — control schema evolution
- [Supported sources — Summary](./sources/summary.md) — all available source types
