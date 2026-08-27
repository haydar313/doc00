
# ☁️ Azure Table Source

The `azure_table` source connector allows you to extract data from [Azure Table Storage](https://learn.microsoft.com/en-us/azure/storage/tables/table-storage-overview) using the EL Framework.

---

## 🔐 Credentials

Define your connection to Azure Table Storage under the `azure_table.credentials` section:

| Field      | Description                                                                 |
|------------|-----------------------------------------------------------------------------|
| `endpoint` | The full endpoint URL of the Azure Table Storage account. e.g: `https://<your_storage_account>.table.core.windows.net`|
| `sas_token`| A Shared Access Signature (SAS) token granting time-limited access.         |

---

## 📄 `resource_name`: `azure_table_full_mode`

The `azure_table_full_mode` resource is used to extract **entire tables** from Azure Table Storage.

### 📋 Table Config Parameters

Each table entry supports the following attributes:

| Attribute     | Description                                      |
|---------------|--------------------------------------------------|
| `table_name`  | Name of the Azure table to extract               |
| `chunk_size`  | (Optional) Number of rows per extraction chunk. Default is `10000` |

!!! warning "Incremental Mode Not Supported"
    Incremental extraction is **not yet supported** for `azure_table`.  
    If you require it for your use case, please reach out to the EL Framework team.

---

## 📦 Example Configuration

Here’s an example YAML configuration that uses `azure_table_full_mode`:

```yaml title="el/azure_table.yml"
auto_compile_prod_from_stage_target: False

stage:
  sources:
    azure_table:
      credentials_expire_date: 2027-03-01
      credentials:
        endpoint: "https://dfacdbtpoc.table.core.windows.net"
        sas_token: "{{EL-MFG-STG--TEST-AZURE-TABLE-SAS}}"
      azure_table_full_mode:
        - table_name: testtable
          chunk_size: 1000

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
      schema_contract: add_new_column
```

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../../elt_introduction.md).
- [EL Introduction](../introduction.md) — how Extract-and-Load works
- [Config YML file explained](../yaml_config_file_explained.md) — how every source is configured
- [Supported sources — Summary](./summary.md) — the full connector list
