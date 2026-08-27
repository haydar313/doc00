
# 📤 `el out` – Exporting from LakehouseOut

The `el out` command is used to **copy files from `lakehouseout`** to external destinations such as **SQL Databases**, **SharePoint** or **filesystem**.

📚 For more background on LakehouseOut, refer to the [Unload & Export Guide](../../dbt/user_guide/unload_export.md).

---

## 🌐 Supported Destinations

Currently, `el out` supports the following destinations:

- ✅ **Filesystem** (using the `copy_files` resource_name)
- ✅ **SQL Database**
- ✅ **SharePoint**
- ✅ **Custom destinations** (for example calling an API)

---

## 🧱 Implementation Details

The `el out` feature is implemented as a **resource plugin** under the [`filesystem`](./filesystem.md) source. It provides two specialized resource types:

---

## 🗂️ `resource_name: copy_files` (For filesystem destinations)

This resource allows copying files from `lakehouseout` to a **filesystem destination**.

When define attributes for [`copy_files`](./filesystem.md#copy_files), you must set the `destination_cloud` accordingly.

### 📄 Example for MTS2 destination

```yaml title="el/mts2_out.yml"
auto_compile_prod_from_stage_target: true
stage_to_prod_config_mapping:
  - {"pattern": "mts2.preprod.inetpsa.com", "replacement": "mts2.inetpsa.com"}
  - {"pattern": "lakehouseoutstage", "replacement": "lakehouseout"}

stage:
  sources:
    filesystem:
      credentials: 
        azure_storage_account_name: 'lakehouseoutstage'
        
      copy_files:
        - table_name: TITAN_MEASURES
          bucket_url: "az://qdplupload/titan/"
          file_pattern: "TITAN_MEASURES*"
          destination_cloud: sftp
          delete_after_copy: true

  destination:
    filesystem:
      credentials:
        sftp_username: "MWPDQA08"
        sftp_password: "{{EL-QLT-STG--QDP-MTS2-MWPDQA08}}"  
      bucket_url: "{{DLT_BUCKET_URL}}"
      el_out_destination_bucket_url: "sftp://mts2.preprod.inetpsa.com/MWPDQA08/"
      region_code: ee
      application_data_source_code: lakehouseout  # must set to 'lakehouseout' for `el out`
      business_domain_code: qlt
```

### 📄 Example for S3 destination


```yaml title="el/s3_out.yml"
auto_compile_prod_from_stage_target: true
stage_to_prod_config_mapping:
  - {"pattern": "lakehouseoutstage", "replacement": "lakehouseout"}

stage:
  sources:
    filesystem:
      credentials: 
        azure_storage_account_name: 'lakehouseoutstage'
        
      copy_files:
        - table_name: TITAN_MEASURES
          bucket_url: "az://qdplupload/titan/"
          file_pattern: "TITAN_MEASURES*"
          destination_cloud: aws
          delete_after_copy: true

  destination:
    filesystem:
      credentials: {} # done with custom env_vars (DLT_PROJECT_AWS_ROLE_ARN), {} is needed here !
      bucket_url: "{{DLT_BUCKET_URL}}"
      el_out_destination_bucket_url: "s3://testdltdata/datapath/"
      region_code: ee
      application_data_source_code: lakehouseout  # must set to 'lakehouseout' for `el out`
      business_domain_code: qlt
```

See more details about setup AWS credentials in the [Filesystem source documentation](./filesystem.md#-credentials-setup).

---

## 🗄️ `resource_name: copy_files_to_database`

This resource allows copying files from `lakehouseout` to a **SQL database table**.

### 🔧 Configuration Parameters

It shares the same attributes as [`copy_files`](./filesystem.md#resource_name-copy_files), with **additional fields**:

| Parameter             | Description |
|------------------------|-------------|
| `database_credentials` | Connection details to the target database |
| `schema_name`          | Schema in which to write the table |
| `write_disposition`    | Only `append` is supported |
| `included_columns`     | Optional list of columns to include in the insert |

!!! warning "File Format Support"
    Only **Parquet** files are supported for `copy_files_to_database`.

!!! warning "Size Limitation"
    This uses `pandas.DataFrame.to_sql()` internally, which is not efficient for large files.  
    ⚠️ Recommended for **small-sized** files only — control size during [`dbt unload`](../../dbt/user_guide/unload_export.md).

### 📄 Example: Copy to SQL Database

```yaml title="el/sql_out.yml"
auto_compile_prod_from_stage_target: True
stage_to_prod_config_mapping:
  - {"pattern": "lakehouseoutstage", "replacement": "lakehouseout"}

stage:
  sources:
    filesystem:
      credentials: 
        azure_storage_account_name: 'lakehouseoutstage'
        database_credentials: 
          drivername: "mssql+pymssql"
          database: el-fmk-poc
          username: "{{EL-MFG-STG--TEST-USERNAME}}"
          password: "{{EL-MFG-STG--TEST-PASSWORD}}"
          host: el-fmk-poc.database.windows.net
          port: 1433

      copy_files_to_database:
        - table_name: test_out_to_sql
          bucket_url: "az://trecupload/stage/"
          file_pattern: "^mdt_table_tag_mapping.*[.]parquet.*"
          delete_after_copy: True
          schema_name: dbo
          included_columns:
            - gn_table_database_name
            - gn_table_name

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: lakehouseout
      business_domain_code: ict
      schema_contract: add_new_column
```

---

## 🗂️ `resource_name: copy_files_to_sharepoint`

This resource copies files from `lakehouseout` to a **SharePoint document library**.

### 🔧 Configuration Parameters

In addition to `copy_files` fields, the following are required:

| Parameter             | Description |
|------------------------|-------------|
| `sharepoint_credentials` | A dictionary containing: `site_id`, `tenant_id`, `client_id`, `client_secret` |
| `upload_folder_path` | SharePoint folder path where files will be copied |
| `retention_period_days` | Number of days to retain files in SharePoint before deletion |

### 📄 Example: Copy to SharePoint

```yaml title="el/sharepoint_out.yml"
auto_compile_prod_from_stage_target: True
stage_to_prod_config_mapping:
  - {"pattern": "lakehouseoutstage", "replacement": "lakehouseout"}

stage:
  sources:
    filesystem:
      credentials_expire_date: 2027-03-01
      credentials:
        azure_storage_account_name: 'lakehouseoutstage'
        sharepoint_credentials:
          site_id: 54106d5e-a71e-44db-9b16-8b251c861ed4
          tenant_id: d852d5cd-724c-4128-8812-ffa5db3f8507
          client_id: "{{EL-MFG-STG--TEST-SHAREPOINT-CLIENT-ID}}"
          client_secret: "{{EL-MFG-STG--TEST-SHAREPOINT-CLIENT-SECRET}}"

      copy_files_to_sharepoint:
        - table_name: test_out_adls
          bucket_url: "az://trecupload/stage/"
          file_pattern: "^vw_ft_t_recall_interview_customers.*[.]csv.*"
          delete_after_copy: False
          upload_folder_path: General/EL_FMK_TEST

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: lakehouseout
      business_domain_code: ict
      schema_contract: add_new_column
```

---

## 🛠️ `resource_name: copy_files_to_custom_destination`

This resource allows copying files from `lakehouseout` to a **custom destination** such as an API endpoint.

### 🔧 Configuration Parameter

With `copy_files_to_custom_destination`, you can define a custom function to process the files from `lakehouseout`.
Framework allows you to specify a custom Python function that will be called with the DataFrame containing the data from the files. 

Each file will be passed as a separate DataFrame to the function, and you can implement any custom logic to handle the data, such as saving it to a specific format back to `lakehouseout` or uploading it to an external service.

In addition to `copy_files` fields, the following are required:

| Parameter             | Description |
|------------------------|-------------|
| `path_to_custom_func` | Path to the custom python function to call |
| `custom_func_name` | Name of the custom python function to call |
| `kwargs` | Dictionary of keyword arguments to pass to the custom function |
| `if_upload_generated_files_to_source` | Boolean indicating if files should be uploaded back to lakehouseout, default: `False` |
| `generated_files_local_path` | Local path where generated files are stored (if `if_upload_generated_files_to_source` is `True`), default: `./generated_files` |

### 📄 Example: Copy to Custom Destination

=== "el/custom_out.yml"
    ```yaml
    auto_compile_prod_from_stage_target: True
    stage_to_prod_config_mapping:
      - {"pattern": "lakehouseoutstage", "replacement": "lakehouseout"}
    stage:
      sources:
        filesystem:
          credentials: 
            azure_storage_account_name: 'lakehouseoutstage'

          copy_files_to_custom_destination:
            - table_name: out_to_custom
              bucket_url: "az://trecupload/stage/"
              file_pattern: "mdt_table_tag_mapping.*[.]parquet.*"
              delete_after_copy: True
              kwargs: {"arg_1": "test_arg_1"}  
              path_to_custom_func: el/test_out.py
              custom_func_name: out_to_custom
              if_upload_generated_files_to_source: True
              generated_files_local_path: "./generated_files"
    
      destination:
        filesystem:
          layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
          bucket_url: "{{DLT_BUCKET_URL}}" 
          region_code: ee
          application_data_source_code: lakehouseout
          business_domain_code: ict
    ```

=== "el/test_out.py"
    ```python

    import pandas as pd

    def out_to_custom(df:pd.DataFrame, arg_1:str) -> None:
        chunk_size = 10000

        for start in range(0, len(df), chunk_size):
            chunk = df.iloc[start:start + chunk_size]
            # save the chunk to a file
            chunk.to_csv(f"./generated_files/chunk_{start // chunk_size}.csv", index=False)
    ```

!!! warning "Custom Function Requirements"
    The custom function must accept a DataFrame(`df`) as the first argument and any additional keyword arguments defined in `kwargs`.

!!! warning "Not Recommended"
    Avoid using `copy_files_to_custom_destination` if possible, as it requires custom Python code and may not be as efficient/secure as other built-in methods.

---

## 🛠️ `resource_name: copy_files_to_custom_destination_from_file`

This resource allows copying files from `lakehouseout` to a **custom destination** such as an API endpoint, using a custom function that processes files directly.

### 🔧 Configuration Parameter

With `copy_files_to_custom_destination_from_file`, you can define a custom function to process the files from `lakehouseout`.
Framework allows you to specify a custom Python function that will be called with the file directly.

Each file will be passed as a separate [`FileItemDict`](https://dlthub.com/docs/dlt-ecosystem/verified-sources/filesystem/advanced#fileitem-representation) to the function, and you can implement any custom logic to handle the file, such as adding a custom header or uploading it to an external service.

In addition to `copy_files` fields, the following are required:

| Parameter             | Description |
|------------------------|-------------|
| `path_to_custom_func` | Path to the custom python function to call |
| `custom_func_name` | Name of the custom python function to call |
| `kwargs` | Dictionary of keyword arguments to pass to the custom function |
| `generated_files_local_path` | Local path where generated files are stored, default: `./generated_files` |


### 📄 Example: Copy to Custom Destination From File


=== "el/custom_out_file.yml"
    ```yaml
    auto_compile_prod_from_stage_target: True
    stage_to_prod_config_mapping:
      - {"pattern": "lakehouseoutstage", "replacement": "lakehouseout"}
    stage:
      sources:
        filesystem:
          credentials: 
            azure_storage_account_name: 'lakehouseoutstage'

          copy_files_to_custom_destination_from_file:
            - table_name: out_to_custom
              bucket_url: "az://trecupload/stage/"
              file_pattern: "mdt_table_tag_mapping.*[.]parquet.*"
              delete_after_copy: True
              kwargs: {"arg_1": "test_arg_1"}  
              path_to_custom_func: el/test_out.py
              custom_func_name: out_to_custom
              generated_files_local_path: "./generated_files"
    
      destination:
        filesystem:
          layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
          bucket_url: "{{DLT_BUCKET_URL}}" 
          region_code: ee
          application_data_source_code: lakehouseout
          business_domain_code: ict
    ```

=== "el/test_out.py"
    ```python

    import pandas as pd
    from dlt.common.storages.fsspec_filesystem import FileItemDict

    def out_to_custom(file_item: FileItemDict, arg_1:str) -> None:
        with file_item.open() as f:
            df = pd.read_parquet(f)
            print(f"Custom output function called with arg_1: {arg_1}")
            print(df.head())    
    ```

!!! warning "Custom Function Requirements"
    The custom function must accept a `FileItemDict` as the first argument and any additional keyword arguments defined in `kwargs`.

!!! warning "Not Recommended"
    Avoid using `copy_files_to_custom_destination_from_file` if possible, as it requires custom Python code and may not be as efficient/secure as other built-in methods.

---

## 🛠️ `resource_name: copy_files_to_mail`

This resource allows you to attach files from lakehouseout to an email that will be sent to a list of recipients.
You can also specify both the email header (subject) and body.

### 🔧 Configuration Parameter

To correctly define a `copy_files_to_custom_destination` task, you must specify the following mandatory parameters:


| Parameter             | Description |
|------------------------|-------------|
| `path_to_custom_func` | Path to the custom python function to call |
| `custom_func_name` | Name of the custom python function to call |
| `kwargs` | Dictionary of keyword arguments to pass to the custom function |
| `generated_files_local_path` | Local path where generated files are stored, default: `./generated_files` |
| `delivery_to` | list of recipients to send the email to |
| `email_subject` | subject of the email |
| `email_body` | body of the email |

The step will be the following:
1. the `custom_func_name` python function will be called passing a df containing your extracted data and the `kwargs` defined as parameter;
2. A mail is automatically constructed using `email_subject` and `email_body`, and all the files saved into `generated_files_local_path` will be attached;
3. Mail is sent to `delivery_to` recipients

### 📄 Example: Copy to Mail

=== "el/custom_out.yml"
    ```yaml
    auto_compile_prod_from_stage_target: True
    stage:
      sources:
        filesystem:
          credentials: 
            azure_storage_account_name: 'lakehouseoutstage'

          copy_files_to_mail:
          
            - table_name: out_to_custom
              bucket_url: "az://gpmiupload/send_mail/"
              file_pattern: "BD_ORDINI_ALKO[.]parquet.*"
              delete_after_copy: True
              kwargs: { 
                "filename": "BD_ORDINI_ALKO.csv",
                "zip_file": True,
                zip_folder_name: "BD_ORDINI_ALKO"

              }
              path_to_custom_func: el/python/csv_manager.py
              custom_func_name: save_df_to_csv
              if_upload_generated_files_to_source: False
              generated_files_local_path: "./generated_files"
              delivery_to: ['sd93757@stellantis.com']
              email_subject: "B2B data file"
              email_body: see attached file


      destination:
        filesystem:
          layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
          bucket_url: "{{DLT_BUCKET_URL}}" 
          region_code: ef
          application_data_source_code: lakehouseout
          business_domain_code: gpm
    ```

=== "el/csv_manager.py"
    ```python
    import os
    import zipfile
    import pandas as pd

    def save_df_to_csv(
        df: pd.DataFrame,
        filename: str,
        zip_file: bool = False,
        zip_folder_name: str | None = None
    ):
        """
        Save a DataFrame as a CSV file into ./generated_files.
        Optionally compress the CSV into a ZIP archive.

        Parameters
        ----------
        df : pd.DataFrame
            DataFrame to be saved
        filename : str
            CSV file name (e.g. 'output.csv')
        zip_file : bool, optional
            If True, create a ZIP archive
        zip_folder_name : str | None, optional
            Name of the folder inside the ZIP archive (required if zip_file=True)
        """

        base_dir = "./generated_files"
        os.makedirs(base_dir, exist_ok=True)

        csv_path = os.path.join(base_dir, filename)

        # Save DataFrame to CSV
        df.to_csv(csv_path, index=False)
        print(f"CSV file saved at: {csv_path}")

        if zip_file:
            if not zip_folder_name:
                raise ValueError("zip_folder_name is required when zip_file=True")

            zip_path = os.path.splitext(csv_path)[0] + ".zip"

            # Create ZIP archive
            with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as zf:
                arcname = os.path.join(zip_folder_name, filename)
                zf.write(csv_path, arcname=arcname)

            print(f"ZIP file created at: {zip_path}")

            # Remove original CSV file after zipping
            os.remove(csv_path)
            print(f"Original CSV file removed: {csv_path}")

        return True
    ```

!!! Warning "Produced file extension"
    The file produced by the spool process must be a `parquet` file, every tipe of conversion is then possible with your custom python script

!!! warning "Custom Function Requirements"
    The custom function must accept a DataFrame(`df`) as the first argument and any additional keyword arguments defined in `kwargs`.

!!! warning "Not Recommended"
    Avoid using `copy_files_to_mail` if possible, as it requires custom Python code and may not be as efficient/secure as other built-in methods.
    Before using it, evaluate if it's possible to achieve the same result using [custom notifications](../monitoring/custom_monitoring.md)

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../../elt_introduction.md).
- [EL Introduction](../introduction.md) — how Extract-and-Load works
- [Config YML file explained](../yaml_config_file_explained.md) — how every source is configured
- [Destination](../destination.md) — configuring where data lands
