
# 🚀 Getting Started with EL Framework

This document provides a guide for initializing an EL project, installing the `el_fmk` package, running local tasks, and generating DBT Standard Layer models.

---

## 🧱 Init from Template

The EL project template is embedded in [`snowflake-dbt-template`](https://github.psa-cloud.com/lhs17/snowflake-dbt-template).

📘 Follow the [template introduction](https://github.psa-cloud.com/lhs17/snowflake-dbt-template) to get started with your EL project.

---

## 📦 Install `el_fmk` Package

`el_fmk` is packaged as a Python package and wraps the [DLT (Data Load Tool)](https://dlthub.com/docs/intro) to simplify local and deployed EL execution.

➡️ After [setting up your Python environment](https://github.psa-cloud.com/lhs17/snowflake-dbt-template/blob/master/how_to/set_up_python_environment.md), install `el_fmk`:

```sh
pip install -i http://repository.inetpsa.com/api/pypi/pypi-virtual/simple --trusted-host repository.inetpsa.com --timeout=180 fmk02-el_fmk -U --no-cache
```

!!! danger "Proxy notice"
    If you're connected via VPN, no proxy setup is needed.  
    To disable proxy settings on Windows:
    ```cmd
    set http_proxy=
    set https_proxy=
    ```

---

## 🐍 Python Script for Local Run

Your project will include a script like `el/local_run.py` for local development and execution:

```python
from pathlib import Path
import os
from dotenv import load_dotenv
from el_fmk.local_mode.el_runner import ElRunner

def main():
    config_yml_path = Path(r"./el/brc.yml")

    runner = ElRunner(
        config_yml_path=config_yml_path,
        domain_name="mfg",
        project_name="brc_elt",
        target="lab",
    )

    runner.check(test_connection=True)  # Set to False to skip DB connection test

    dfs = runner.run(
        limit=1,
        generated_sl_models=False,
        loader_file_format="parquet"
    )
    if dfs:
        print(dfs[0])

if __name__ == "__main__":
    load_dotenv()
    main()
```

!!! danger "Windows libraries"
    On Windows, you may need to install additional libraries for older Oracle DB or IBM DB2. See:

    - [Oracle DB ≤ 11.2](./el_local_troubleshooting.md#oracle-db-112)
    - [IBM DB2](./el_local_troubleshooting.md#ibm-db2)

---

## 🧪 `el_fmk` CLI

You can also execute EL tasks in local mode using the CLI:  
📄 See [**el_fmk CLI Docs**](./el_fmk_cli.md#local) for command syntax and examples.

---

## ⚙️ Configuration YAML

The configuration files (usually under the `el/` folder) define the extraction logic.

📄 More on YAML config: [YAML Config Guide](./yaml_config_file_explained.md)

### 🧾 Sample Config

```yaml title="el/brc.yml"
auto_compile_prod_from_stage_target: false

lab:
  sources:
    sql_database:
      credentials:
        drivername: "oracle+oracledb"
        username: BRC_SD41847
        password: "{{EL-MFG-LAB--BRC-ELT-BRC-SD41847-PWD}}"
        host: pyox2k01.inetpsa.com
        port: 1521
        query: {"service_name": "BRCEX_PP2"}
      sql_tables:
        - table_name: qmng029_qfs
          schema_name: BRC07
          is_incremental: False
          chunk_size: 10_000
        - table_name: qmng022_clms_warr
          schema_name: BRC07
          is_incremental: True
          cursor_field: dc_date_maj
          initial_value: 2024-08-01
          chunk_size: 100_000

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: brc_elt
      business_domain_code: mfg
      schema_contract: add_new_column
```

- `sql_database` → source_type  
- `sql_tables` → resource_name
- `credentials` → connection details  
- `destination` → file output structure

!!! warning "Environment variables"
    Strings like `{{...}}` are automatically resolved using `.env` variables at runtime.

!!! tip "DLT_BUCKET_URL"
    When running locally, ensure `DLT_BUCKET_URL` is set in your `.env` file to write extracted files to the local file system.

📖 For a full list of supported sources, see [Supported Sources](./sources/summary.md)

---

## 🏗️ DBT Standard Layer Models

To generate DBT Standard Layer Models, set:

```python
runner.run(generated_sl_models=True)
```

📁 Models will be saved in the `dbt/` folder and are fully compatible with our [standard layer specs](../dbt/user_guide/landingzone_to_standard_layer.md).


### 📄 Generated DBT Models without local run EL

There could cases that you are not able to run EL locally, but you still want to generate DBT models. You can do this by using the `generate_dbt_files_from_schema_yml` method of the `ElRunner` class. This will require downloading the [schema contract](./schema_contract.md) YAML file from airflow mode.

Below is an example of how to use this method:

```python

from pathlib import Path

from el_fmk.local_mode.el_runner import ElRunner


runner = ElRunner(
    config_yml_path=config_yml_path, 
    target="stage", 
    project_name="test", 
    domain_name="mfg",
)

runner.generate_dbt_files_from_schema_yml(
    schema_yml_path=Path("./el/_schema/faker/el_mfg_test_faker_local_mode.schema.yaml"),
    project_dir=Path("."),
)
```

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../elt_introduction.md).
- [EL Introduction](./introduction.md) — how Extract-and-Load works
- [Troubleshooting local mode](./el_local_troubleshooting.md) — fixes for common local setup issues
- [el_fmk CLI](./el_fmk_cli.md) — run EL tasks from the command line
