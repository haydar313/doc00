
# ⚗️ EL Framework on Databricks 

Although the EL Framework is primarily built for **Extract & Load to the Data Lake**, it can also be run in **Databricks Lab environments** for experimentation and development purposes.

!!! danger "⚠️ Not for Production Use"
    Running EL Framework on Databricks is **strictly for lab/dev use only**. Unless derogation approved by solution architects.

---

## 📦 Installation

Run the following commands inside your Databricks Lab Notebook to install `el-fmk`:

```python
artifactory_url = dbutils.secrets.get(scope="Datalab", key="ARTIFACTORY_URL")
%set_env PIP_EXTRA_INDEX_URL=$artifactory_url
%pip install fmk02-el_fmk
```

```python
%restart_python
```
when running in notebook, `%restart_python` is required.

### Serverless compute setup

```python
from el_fmk.local_mode.patch import databricks_serverless_setup

databricks_serverless_setup()
```

### Cluster compute setup

!!! warning "Name Conflict with `dlt`"
    Databricks ships its own module called `dlt` (Delta Live Tables). To avoid conflicts with [DLT Hub](https://dlthub.com), follow [these special instructions](https://dlthub.notion.site/Databricks-notebook-instructions-980832a90fab4a98b6c8aa010d47646e). This is not required for serverless compute. See [init.sh example](https://github.psa-cloud.com/lhs07/wcc-ml/blob/prod/init_elfmk.sh)

---

## 🚀 Quick Start

### ✅ 1. Create a Config File

You’ll define the data source (e.g. `faker`) and specify Databricks as the destination:

```python
from pathlib import Path

config_string = """
stage:
  sources:
    data_generator:
      faker:
        - table_name: dummy_test_table
          number_of_records: 10
          column_names:
            - uuid4
            - name
            - address
            - country

  destination:
    databricks:
      credentials:
        catalog: labcatalog
      staging_volume_name: labcatalog.sd41847.my_volume
      write_disposition: replace
"""

config_yml_path = Path('my_el_job.yml') 
with config_yml_path.open('w') as f:
    f.write(config_string)
```

You can replace the source with [any other source](./sources/summary.md) supported by el-fmk.

---

### ▶️ 2. Run the EL Job

```python
from el_fmk.local_mode.databricks_runner import DatabricksRunner

runner = DatabricksRunner(
    config_yml_path=config_yml_path, 
    target="stage", 
    project_name="test", 
    domain_name="mfg",
    dev_mode=False,
    schema_name="sd41847",
    compute_type="serverless",    # or cluster
)
runner.run(
    limit=None,
    refresh="drop_sources", #drop previous data & states (should NOT use in prod)
)  
```

---

### 🔍 3. Check the Output

Use SQL to query the output in your Databricks catalog:

```sql
%sql SELECT * FROM labcatalog.sd41847.dummy_test_table;
```

---

### 🧹 4. Clean Up Working Directory

```python
runner.clean_work_dir()

```

---

## 📂 Example with SharePoint

Below is a YAML example showing how to extract data from SharePoint files 📑 and then load it into Databricks 🚀.

```yaml 
auto_compile_prod_from_stage_target: true

stage:
  sources:
    sharepoint:
      credentials_expire_date: 2027-03-01
      credentials:
        tenant_id: d852d5cd-724c-4128-8812-ffa5db3f8507
        site_id: 54106d5e-a71e-44db-9b16-8b251c861ed4
        client_id: "{{EL-MFG-STG--TEST-SHAREPOINT-CLIENT-ID}}"
        client_secret: "{{EL-MFG-STG--TEST-SHAREPOINT-CLIENT-SECRET}}"

      sharepoint_files:
        - table_name: table_1
          folder_path: General/EL_FMK_TEST
          file_name_startswith: ct_checkbox_reg
          pattern: .*[.]xlsx
          file_type: excel
          archive_after_load: false
          pandas_kwargs:
            sheet_name: 0

        - table_name: table_2
          folder_path: General/EL_FMK_TEST
          file_name_startswith: QFS_20241009
          pattern: .*[.]xlsx
          file_type: excel
          archive_after_load: true
          pandas_kwargs:
            sheet_name: 0

  destination:
    databricks:
      credentials:
        catalog: labcatalog
      staging_volume_name: labcatalog.sd41847.my_volume
      write_disposition: replace
```

See full documentation regarding [sharepoint source](./sources/sharepoint.md).

### Optional: Use SharepointClient directly

You can also use SharepointClient directly to upload/download files.

```python
from el_fmk.sources.sharepoint.helpers import SharepointClient

site_id = "your_site_id"
tenant_id = "d852d5cd-724c-4128-8812-ffa5db3f8507"
client_id = "your_client_id"
client_secret = "your_client_secret"

client = SharepointClient(
    site_id=site_id, 
    tenant_id=tenant_id, 
    client_id=client_id, 
    client_secret=client_secret,
)
client.connect()
print(f"Connected to SharePoint site: {client.site_info}")
```

```python
with open(f"/Volumes/labcatalog/sd41847/my_volume/test_1.csv") as f:
    client.upload_file(
        file_content=f, 
        file_name="test_1.csv", 
        upload_folder_path="General/el_framework_test/",
    )
```

---

## 📁 Example with Filesystem

Below is a YAML example showing how to copy files from S3 into Databricks volume 🚀.

```yaml
lab:
  sources:
    filesystem:
      credentials:  # if empty will try to use env vars

      copy_files:
        - table_name: test_s3
          bucket_url: "s3://s3-landingzone-9212-d-001/training/"
          file_pattern: "^test.*[.]csv"


  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "/Volumes/labcatalog/sd41847/my_volume/"  #Databricks volume path as destination
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict

```

See full documentation regarding [filesystem source](./sources/filesystem.md).

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../elt_introduction.md).
- [EL Introduction](./introduction.md) — how Extract-and-Load works
- [Get started in local mode](./get_started_in_local_mode.md) — the standard local workflow
- [el_fmk CLI](./el_fmk_cli.md) — command-line execution
