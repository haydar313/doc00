
## 🚀 Deploying EL Tasks to Airflow

### 📦 Request the CI/CD Pipeline

To deploy an EL task to Airflow, you’ll need to request a CI/CD pipeline—similar to the process for DBT projects.

- For detailed instructions, see [CI/CD Setup](../dbt/cicd/cicd_pipelines_logical.md).
- For lab environments, refer to the [dbt-projects-cicd-lab](https://github.psa-cloud.com/lhs17/dbt-projects-cicd-lab) repository.

---

### 🛠️ Define `dags.yml`

The `dags.yml` file defines which EL tasks are deployed to Airflow. It should be located in your project's `airflow/` directory.

##### Example `dags.yml`

```yaml title="airflow/dags.yml"
version: 1

cloud: azure
platform: snowflake_global

# Framework versions – check the latest at:
# https://pages.github.psa-cloud.com/lhs17/doc00/development_guidelines/dbt/framework_versions/
framework_version: 0.4.9
image_version: 1.8.1b
stla_utils_version: 0.4.6
el_fmk_version: 0.5.3

domain_name: mfg
project_name: brc_elt

if_auto_dag_generation: True

dags: 
  - dag_name: extract_load_and_transform
    cron: 0 4 * * *   # Either 'cron' or 'triggers' must be defined, not both
    tasks: 
      - task_name: extract_from_brc
        command_type: el run
        config_yml_path: el/brc.yml
        source_type: sql_database
        resource_name: sql_tables
        if_one_table_per_task: true
```

**Notes:**

- `command_type` should be either [`el run`] , [`el init`] or [`el partition`] — see [Extracting Large Historical Data](./el_init_and_el_run.md)
- `config_yml_path`: path to your EL config file.
- `source_type`: type of data source — see [source_type](./yaml_config_file_explained.md#source_type).
- `resource_name`: resource to extract from — see [resource_name](./yaml_config_file_explained.md#resource_name).

For full details on configuring the `dags.yml`, see [Pipeline Setup Guide](../dbt/user_guide/setup_pipeline.md).

### ⚙️ Airflow Mode – Runtime Options

When triggering a DAG manually in Airflow, you can specify runtime options as shown below:

![Airflow run time options](./images/airflow_run_time_options.png)

Available runtime options:

- `--refresh drop_sources` → Drops tables and pipeline state for a source. See [DLT documentation](https://dlthub.com/docs/general-usage/pipeline#drop-tables-and-pipeline-state-for-a-source-with-drop_sources)
 for details.
- `--schema_contract sync_all_columns` → Overrides the schema contract for the DAG run (e.g., set to `sync_all_columns`).

- `--dev_mode true` → Enables development mode for the manual DAG run, similar to running in local mode.

- `--generated_sl_models true` → Generate DBT SL yaml files, and send it into landingzone.

---

## 🔐 EL Framework Secrets Management

### Azure (Snowflake Global)

#### Store Secrets in Azure Key Vault

Secrets used in Airflow must be stored in Azure Key Vault in advance. These secrets are accessed as environment variables at runtime.

##### ⚠️ Secret Naming Convention

The secret name must follow this format:

```
EL-<DOMAIN>-<ENV>--<PROJECT>-<SECRET_NAME>
```

- `<ENV>` must be one of: `LAB`, `STG`, or `PRD` (all uppercase).
- Use dashes `-`, not underscores `_`.

**Example:**  
For the `mfg` domain and project `brc_e` in staging:  
`EL-MFG-STG--BRC-E-PASSWORD`

##### 🔑 How to Add a Secret

1. Go to [LakeHouseLandingZoneKV](https://portal.azure.com/#@shiftup.onmicrosoft.com/resource/subscriptions/24ecd15b-fbf4-4574-b22d-57ff83e2c440/resourceGroups/LakeHouseKeysRG_Prod/providers/Microsoft.KeyVault/vaults/LakeHouseLandingZoneKV/secrets)
2. Click `+ Generate/Import`
3. Enter the secret name and value, then click `Create`

![Add Secret Step 1](./images/kv_how_to_1.png)  
![Add Secret Step 2](./images/kv_how_to_2.png)

##### 🔁 Secret Dispatch

Secrets are automatically synced every **hour** via an automation account.  
You can monitor the status in the Snowflake table:  
`DB_MANAGEMENT.SECURITY.SECRET_DISPATCH_LOGS`

---

### AWS (Snowflake NA)

#### Request Admin to Add Secrets in AWS Secrets Manager

Secrets for Airflow in AWS must be managed by the Admin Team.

##### ⚠️ Secret Naming Convention

Use the same naming format as in Azure:

```
EL-<DOMAIN>-<ENV>--<PROJECT>-<SECRET_NAME>
```

**Example:**  
For the `rna` domain and project `brc_e` in staging:  
`EL-RNA-STG--BRC-E-PASSWORD`

##### 🧑‍💻 How to Proceed

There is one AWS Secrets Manager per environment (LAB, STG, PRD).  
To have your secrets added, please contact:  
📧 `vijaykumar.jatam@stellantis.com`

---

### 🔑 Keyfile management

For certain use cases, you may need to manage keyfiles (e.g., for accessing secure data sources).

In **Airflow mode**, keyfiles are generated automatically at runtime and stored securely. Their **content** is handled like any other secret, as described above.

**To provide your own keyfile:**

- Step1 : **Base64-encode the keyfile content**

   Convert your certificate or PEM file to a Base64-encoded string using the following script:

   ```python
   from pathlib import Path
   from el_fmk.local_mode.helpers import b64_encode_text_file

   credentials_file_path = Path("path/to/credentials.pem")
   b64_encoded_credentials = b64_encode_text_file(credentials_file_path)

   print(b64_encoded_credentials)
   ```

- Step2 : **Store the encoded value as a secret**

   Set the Base64 string as the environment variable:

   ```
   EL-<DOMAIN>-<ENV>--<PROJECT>-<SECRET_NAME>-KEYFILE-AS-B64
   ```

   Append `KEYFILE-AS-B64` to the secret name, then store it in your key vault as with other secrets.

- Step3 : **Automatic mounting at runtime**

   The keyfile will be decoded and mounted into the Airflow worker pods automatically at runtime, making it accessible to your tasks.
   > The decoding will be performed exclusively in Airflow mode, not in local mode.

---


### 📚 Azure Secrets Dispatch – Behind the Scenes (For Info Only)

Here’s how secret propagation works across environments:

![Secret Flow Diagram 1](./images/secret_management_1.png)  
![Secret Flow Diagram 2](./images/secret_management_2.png)

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../elt_introduction.md).
- [EL Introduction](./introduction.md) — how Extract-and-Load works
- [Get started in local mode](./get_started_in_local_mode.md) — test before you deploy
- [Config YML file explained](./yaml_config_file_explained.md) — structure of the EL config
