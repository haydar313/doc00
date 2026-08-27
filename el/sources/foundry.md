
# 🧬 Foundry Source

The **Foundry source** enables the extraction of data from **Palantir Foundry** using its [official API](https://www.palantir.com/docs/foundry/api/v1/general/overview/introduction/).

!!! danger "Not for Production"
    This connector is intended solely for lab/dev environments. Any exception—such as use in production—must be formally approved by the Solution architects.

---

## 🔐 Authentication & Credentials

Foundry API supports two authentication methods:

### 1. Bearer Token (✅ Supported)

```yaml title="el/foundry.yml"
foundry:
  credentials:
    base_url: https://bole.palantirfoundry.fr
    auth:
      auth_type: bearer
      token: "{{EL-MFG-STG--TEST-FOUNDRY-TOKEN}}"
```

This is convenient for development purposes but not recommended for use in production environments.

---

### 2. OAuth2 Client Credentials (✅ Supported)

```yaml title="el/foundry_oauth2.yml"
foundry:
  credentials:
    base_url: https://bole.palantirfoundry.fr
    auth:
      auth_type: oauth2_client_credentials
      client_id: "{{EL-MFG-STG--TEST-FOUNDRY-CLIENT-ID}}"
      client_secret: "{{EL-MFG-STG--TEST-FOUNDRY-CLIENT-SECRET}}"
      access_token_url: default
```

> 🔎 See [REST API credentials guide](./rest_api.md#credentials) for more details.


#### 🔑 el-fmk foundry client_id/client_secret

A predefined service principal with a client_id and client_secret is used for accessing the Foundry API. This is the only supported method for production access.

To manage project-level access, each project must submit a request to the Foundry **admin team** to explicitly authorize this service principal. Access is granted by adding the project to the service principal configuration within Foundry (as illustrated below).

![image](../images/foundry_add_project_access_for_el_fmk.png)

---

## 📄 `resource_name`: `foundry_dataset_last_transaction`

This resource extracts data from a **Foundry dataset** using the **last transaction** of a [snapshot dataset](https://www.palantir.com/docs/foundry/data-integration/datasets/#transaction-types).

### Supported Config Options

| Field | Description |
|-------|-------------|
| `table_name` | Logical name of the extracted table |
| `dataset_rid` | Dataset Resource Identifier (RID) |
| `branch_name` | Dataset branch (default: `master`) |
| `columns` | Optional list of columns to extract (default: all) |
| `is_large_table` | If true, uses optimized extraction for large tables (default: `true`) |
| `chunk_size` | Chunk size for paginated API calls (default: `10000`) |
| `if_raise_on_api_error` | Whether to raise exception on API error (default: `true`) |

!!! warning "Snapshot-only"
    This resource only supports **snapshot** type datasets. Use **Transactional Datasets** with caution.

!!! warning "Foundry dataset name"
    EL Framework expects Foundry dataset names to follow the naming convention: `el_<domain_name>_<project_name>--<free_text>`. If not, an error will be raised.

---

## 🚀 Example: Extract Foundry → Databricks

```yaml title="el/foundry_to_databricks.yml"
stage:
  sources:
    foundry:
      credentials:
        base_url: https://bole.palantirfoundry.fr
        auth:
          auth_type: bearer
          token: "{{EL-MFG-STG--TEST-FOUNDRY-TOKEN}}"

      foundry_dataset_last_transaction:
        - table_name: wcc_ml_export
          dataset_rid: "ri.foundry.main.dataset.81d70f06-750c-4ad3-bd83-708a61d09336"
          is_large_table: false
          chunk_size: 100_000
          if_raise_on_api_error: true

        - table_name: did_new
          dataset_rid: "ri.foundry.main.dataset.6e2cb3ba-45f2-4eb9-809d-c66c81a8e81e"
          is_large_table: true
          chunk_size: 100_000
          if_raise_on_api_error: true

  destination:
    databricks:
      credentials:
        catalog: labcatalog
      staging_volume_name: labcatalog.sd41847.my_volume
      write_disposition: replace
```

---

## ⚠️ Known Limitations

- ❌ **No support** for C3/PI datasets
- ❌ Serverless compute **cannot access Foundry** due to network isolation
- ✅ Use [Clusters](https://pages.github.psa-cloud.com/lhs17/doc00/development_guidelines/databricks/cluster/clusters/) for access

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../../elt_introduction.md).
- [EL Introduction](../introduction.md) — how Extract-and-Load works
- [Config YML file explained](../yaml_config_file_explained.md) — how every source is configured
- [Supported sources — Summary](./summary.md) — the full connector list
