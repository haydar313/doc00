
# 🧩 Creating a Custom Source in EL Framework

This guide explains how to define and use a **custom source** in the EL Framework. A custom source is a Python module that fetches data from systems not natively supported (e.g., niche APIs, proprietary databases).

!!! warning "Warning"
    Creating a custom source should be a **last resort**.  
    ✅ Use existing connectors wherever possible.  
    ⚠️ Custom sources **must be reviewed** by the EL Framework team before being merged.

---

## ✅ Prerequisites

Before proceeding, make sure you:

- Understand the **EL Framework** architecture and how DLT works.
- Are proficient with **Python**.
- Have read the [DLT documentation on resources](https://dlthub.com/docs/general-usage/resource).

---

## 🧱 Step 1: Create the Python Source File

Create a new Python file in your `el/` directory. This file must define:

- One or more **resources** using `@dlt.resource`
- A **source function** using `@dlt.source` to return the resource(s)

### 🧪 Example:

```python
import dlt

@dlt.resource(name="table_name", write_disposition="replace")
def generate_rows(value: str):
    # Produces 10 dummy rows
    for i in range(10):
        yield {"id": i, "example_string": value}

@dlt.source(name="my_source")
def my_source_func_name(value: str):
    # Return a list of DLT resources
    return [generate_rows(value)]
```

📚 More on [DLT resources and sources](https://dlthub.com/docs/general-usage/resource)

---

## 📄 Step 2: Define YAML Configuration

In your EL project’s `el/` directory, create a YAML config file referencing the custom source.

Use:

- `source_type: custom`
- `resource_name: custom_source`

### 🔑 Required Fields

| Field               | Description                                                                 |
|--------------------|-----------------------------------------------------------------------------|
| `kwargs`            | Arguments passed to your `@dlt.source` function (e.g., credentials, params)|
| `path_to_source_func` | Relative path to the Python file containing your custom source            |
| `source_func_name` | Name of the function decorated with `@dlt.source`                           |

### 🧾 Example YAML:

```yaml title="el/custom_source.yml"
auto_compile_prod_from_stage_target: true

stage:
  sources:
    custom:
      custom_source:
        kwargs: 
          value: "1234"
        path_to_source_func: el/python/yield_dict.py
        source_func_name: my_source_func_name

  destination:
    filesystem:
      layout: "{table_name}/{table_name}{load_id}{file_id}.{ext}_{YYYY}{MM}{DD}{HH}{mm}{ss}" # The layout is also fully customizable.
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
```

---

## 📤 Destination Configuration

Configure the `destination` as usual. For full options and examples, see the [Destination Configuration Guide](../destination.md).

---

## ❄️ Snowflake data as custom source input

If your custom source needs to read data from Snowflake, then use it as input to your custom source (e.g: calling API with data read from Snowflake).
You will need request a dedicated snowflake technical user with read access to the required tables/views. The request is done via an email to `lakehouseinfra@stellantis.com` with the following information:

- ELT project name & domain name
- **Required tables/views** with read access
- Justification for the request

Once you got the snowflake_user_id, you can define it in your `dags.yml` file as follows:

```yaml title="airflow/dags.yml" hl_lines="10"
dags: 

- dag_name: my_dag
  tasks: 
  - task_name: my_task
    command_type: el run
    config_yml_path: el/my_yaml.yml
    source_type: custom
    resource_name: custom_source
    snowflake_user_id: MZPxxxxxx
```

In your python code, you will then have access to the snowflake connection as follows:

```python title="el/python/my_custom_source.py"
import dlt
from el_fmk.utils.snowflake_connection import SnowflakeConnection

sf_conn = SnowflakeConnection(query_tag="my_custom_source")
df = sf_conn.query_result_as_df(query)
print(df.head())

... rest of your custom source code ...

```

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../../elt_introduction.md).
- [EL Introduction](../introduction.md) — how Extract-and-Load works
- [Config YML file explained](../yaml_config_file_explained.md) — how every source is configured
- [Supported sources — Summary](./summary.md) — the full connector list
