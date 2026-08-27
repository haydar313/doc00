
# 🗂️ SharePoint Source — EL Framework

This guide explains how to configure an EL task to extract files from **SharePoint** using the EL Framework.

---

## 🔐 Connection Configuration

To connect to SharePoint, define the following under the `sharepoint.credentials` section:

| Field | Description |
|-------|-------------|
| `tenant_id` | Your Azure tenant ID. Usually `d852d5cd-724c-4128-8812-ffa5db3f8507` for Stellantis |
| `site_id` | Unique ID of the SharePoint site |
| `sub_site_id` *(optional)* | ID of the sub-site (if needed) |
| `client_id` | Azure AD app client ID |
| `client_secret` | Azure AD app client secret |

---

### 📌 How to Get `site_id`

1. Navigate to your site (e.g., `https://shiftup.sharepoint.com/sites/QualityDataPlatform/`)
2. Append `/_api/site/id` to the URL
   → Visit: `https://shiftup.sharepoint.com/sites/QualityDataPlatform/_api/site/id`
3. Copy the value shown (see screenshot below)

![How to get site ID](../images/how_to_get_site_id.png)

!!! warning
    You must have **access permission** to the SharePoint site to view the site ID.

---

### 📝 Requesting Client ID & Secret

To get the client ID and client secret, you need launch a request with [SERVICE CATALOG (Register EntraID/M365 Application - Digital Me Portal)](https://digitalme.service-now.com/now/nav/ui/classic/params/target/com.glideapp.servicecatalog_cat_item_view.do%3Fv%3D1%26sysparm_id%3D3ce61e3b937fd6d0fadb39547aba10cc%26sysparm_link_parent%3D8e3a63b9c3b352108342d52f0501313c%26sysparm_catalog%3D54be78d3835a3990378a7b326daad3c8%26sysparm_catalog_view%3Dcatalog_ict_catalog%26sysparm_view%3Dtext_search). Below is the example answer for the form:

1. Application Name: `LKH-<env>-SHP-<SiteName>`
    - `LKH` means lakehouse
    - Replace `<env>` with the environment name (e.g. `LAB`, `STG`, `PRD`)
    - `SHP` means SharePoint
    - Replace `<SiteName>` with the SharePoint site name (e.g. `QualityDataPlatform`)

2. Use Case Description ?

    Example: Access from ELT framework stage environment to QualityDataPlatform sharepoint site https://shiftup.sharepoint.com/sites/QualityDataPlatform, for managing 'Write’ documents through Python scripts launched by ELT Framework.

3. Geographic scope of the application ? 

    - `EMEA` if you are running with ELT framework with Snowflake Global
    - `US` if you are running with ELT framework with Snowflake NA

4. Is for leveraging Azure IDP only ?

    - `No`

5. On which Environment ?

    - Always select `Production` for the environment

6. Is it a MS App/Azure Service ?

    - `Yes` if you are running with ELT framework with Snowflake Global
    - `No` if you are running with ELT framework with Snowflake NA

7. If no, who is the vendor ?

    - `AWS` if you are running with ELT framework with Snowflake NA

8. Server(s) location ? --> leave it empty

9. Cloud provider / location ?

    - `azure / north.europe` if you are running with ELT framework with Snowflake Global
    - `aws / us-east-1` if you are running with ELT framework with Snowflake NA

10. Is Microsoft partner?

    - `Yes` if you are running with ELT framework with Snowflake Global
    - `No` if you are running with ELT framework with Snowflake NA

11. Third vendor inbetween (reseller) ? --> leave it empty

12. First Business owner (email adress) ?

    - First business owner for the SharePoint site

13. Second Business owner (email adress) ?

    - Second business owner for the SharePoint site

14. First ICT Owner (email adress) ? 
    - ICT Owner for the ELT pipeline project which extract data from SharePoint

15. Second ICT Owner (email adress) ? 
    - Please put `florian.moulin@stellantis.com` from central data team as the second ICT Owner, all those requests will be tracked internally by central data team

16. ClientID/Secret ?

    - `Yes`

17. Certificat ?

    - `No`

18. Expiration policy for Secret (Nb Months Maximum value 24) ?
    
    - `24`

19. Permissions ?

    - `Application`

20. Permission Details Descriptions ?

    - `Read` if you don't want archive the file after load
    - `Full` if you want archive the file after load

!!! warning "Client ID and Client Secret"
    After the request is approved, you will receive an email from `BatchAutoO365` with the client ID and client secret, and the email will expire after few days. Please put them in to the [Key Vault](../airflow_mode.md#how-to-put-your-secrets-in-the-azure-key-vault) as soon as possible.

---

## 📦 resource_name: `sharepoint_files`

Use this resource to extract files from a SharePoint document library.

### 🧾 sharepoint_files configs

| Field | Description |
|-------|-------------|
| `name` | Unique resource name. Default: same as `table_name`. Allows multiple resources with the same `table_name` |
| `table_name` | Logical name for the extracted table |
| `folder_path` | Path to the SharePoint folder |
| `file_name_startswith` | Prefix to match file names |
| `pattern` | Regex to match file names (default: `.*`) |
| `file_type` | `excel`, `csv`, `json`, `parquet`, `sas`, `spss`, `sav`, `custom` |
| `path_to_custom_func` | Path to custom parse function (required if `file_type` is `custom`) |
| `custom_func_name` | Custom function name (required if `file_type` is `custom`) |
| `archive_after_load` | Archive file post-load (default: `true`) |
| `archive_folder_name` | Archive folder name (default: `archive`) |
| `pandas_kwargs` | Optional dictionary of arguments for pandas (e.g., `sheet_name`) |
| `limit` | Max number of rows to extract (default: no limit) |
| `file_size_limit` | Max file size (default: 100 MB) |
| `is_compressed_folder` | Set to `true` if folder is zipped (default: `false`) |
| `if_apply_str_to_all_columns` | Cast all columns to `str` (default: `true`), when set to `true`, column with all null value will be ignored. If set to `false`, You should be aware of Pandas' automatic type detection behavior and explicitly set the data type for specific columns using the `dtype` parameter in `pandas_kwargs`. |
| `is_file_incremental` | When `true`, only files with a modification time newer than the last load are processed (incremental by file modification time); when `false` (default), all matching files are processed on every run. Files skipped by the incremental filter are logged. |
| `upload_error_files` | Upload error files to SharePoint error folder (default: `false`) |
| `error_folder_name` | Name of the error folder (default: `error`) |
| `delete_original_error_files` | Delete original file after uploading to error folder (default: `true`) |

!!! tip "Excel Sheets"
    Use `sheet_name_pattern` in `pandas_kwargs` to select sheets by pattern:
    ```yaml
    pandas_kwargs:
      sheet_name_pattern: Sheet.*
    ```

!!! note "file type to pandas function mapping"
    The file type being provided by user will be mapped to the corresponding pandas function to read the file. For example, if the file type is `excel`, the framework will use `pd.read_excel` to read the file. Thus user need provide related `pandas_kwargs` if needed.

!!! info "CSV and Excel NA Handling"
    For `csv` and `excel` file types, the framework automatically sets `keep_default_na: false` in `pandas_kwargs` to prevent pandas from converting certain strings (like "NA", "NULL") into NaN values. You can override this behavior by explicitly setting `keep_default_na` in your `pandas_kwargs`.

!!! warning "if_apply_str_to_all_columns"
    Keep in mind that if you set `if_apply_str_to_all_columns` to `true`, all columns will be loaded as string. When you have empty cell in the file, it will be loaded as `""` string (this could cause rows being discarded if you format check this column using number/datetime type). If you want have it as `null`, you need add `nullif_value: ""` in the [format_check config](../../dbt/user_guide/glossary_config.md#property-modelscolumnsnullif_value)

!!! warning "Folder Path Validation"
    - Folder paths are automatically normalized (leading/trailing slashes removed)
    - Only alphanumeric characters, dashes, underscores, spaces, dots, and single forward slashes are allowed
    - Double slashes (`//`) are not permitted
    - `archive_folder_name` and `error_folder_name` cannot contain slashes

---

### 🧩 Custom Parse Function for `sharepoint_files`

When built-in file types (`excel`, `csv`, `json`, `parquet`, `sas`, `spss`, `sav`) don't meet your needs, you can use `file_type: custom` with a custom parsing function. This is supported since el-fmk version `0.7.8`.

#### 📝 Step 1: Create the Custom Parse Function

Create a Python file in your `el/` directory with a function that:

- Takes a `Path` object as the first parameter
- Accepts `**kwargs` for additional parameters
- Returns an `Iterator[pd.DataFrame]` (yields DataFrames)

##### 🧪 Example Custom Parser

```python title="el/python/custom_sharepoint_parser.py"
from pathlib import Path
from typing import Iterator
import pandas as pd

def parse_custom_excel(file_path: Path, **kwargs) -> Iterator[pd.DataFrame]:
    """
    Custom parser for Excel files with special formatting.
    
    Args:
        file_path: Path to the Excel file
        **kwargs: Additional parameters from pandas_kwargs in YAML
    """
    # Example: Skip first 5 rows, merge headers, custom column names
    df = pd.read_excel(file_path, skiprows=5, **kwargs)
    
    # Apply custom transformations
    df.columns = [col.strip().replace(" ", "_").lower() for col in df.columns]
    
    # Filter out empty rows
    df = df.dropna(how="all")
    
    yield df

def parse_xml_file(file_path: Path, **kwargs) -> Iterator[pd.DataFrame]:
    """
    Custom parser for XML files.
    
    Args:
        file_path: Path to the XML file
        **kwargs: Additional parameters (e.g., xpath, namespaces)
    """
    import xml.etree.ElementTree as ET
    
    tree = ET.parse(file_path)
    root = tree.getroot()
    
    # Extract data from XML
    data = []
    for item in root.findall('.//item'):
        data.append({
            'id': item.find('id').text,
            'name': item.find('name').text,
            'value': item.find('value').text
        })
    
    yield pd.DataFrame(data)
```

!!! tip "Best Practices for Custom Parsers"
    - Always validate the file exists and is readable
    - Handle exceptions gracefully within your function
    - Use `yield` to support large files that need chunking
    - Leverage `**kwargs` to pass pandas parameters from YAML
    - Return consistent DataFrame structure for the same file type

---

#### 📄 Step 2: Configure YAML with Custom Parse Function

Set `file_type: custom` and reference your custom function:

| Field | Required | Description |
|-------|----------|-------------|
| `file_type` | ✅ | Must be `custom` |
| `path_to_custom_func` | ✅ | Relative path to Python file with custom parser |
| `custom_func_name` | ✅ | Name of the parsing function |
| `pandas_kwargs` | ❌ | Optional parameters passed as `**kwargs` to your function |

##### 🧾 Example YAML with Custom Parser

```yaml title="el/sharepoint_custom_parse.yml"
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
        # Example 1: Custom Excel parser with special formatting
        - table_name: custom_formatted_excel
          folder_path: General/EL_FMK_TEST
          file_name_startswith: special_report
          pattern: .*[.]xlsx
          file_type: custom
          path_to_custom_func: el/python/custom_sharepoint_parser.py
          custom_func_name: parse_custom_excel
          archive_after_load: true
          pandas_kwargs:
            usecols: [0, 1, 2, 5]  # Passed to custom function
            dtype: {"column_a": str}

        # Example 2: Custom XML parser
        - table_name: xml_data
          folder_path: General/DataFeeds
          file_name_startswith: feed_
          pattern: .*[.]xml
          file_type: custom
          path_to_custom_func: el/python/custom_sharepoint_parser.py
          custom_func_name: parse_xml_file
          archive_after_load: true
          pandas_kwargs:
            xpath: ".//records/record"

        # Example 3: Standard file type for comparison
        - table_name: standard_excel
          folder_path: General/EL_FMK_TEST
          file_name_startswith: normal_data
          pattern: .*[.]xlsx
          file_type: excel
          archive_after_load: true
          pandas_kwargs:
            sheet_name: 0

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
      confidentiality_tag: c3
```

!!! info "Custom Parser Function Signature"
    Your custom parsing function must follow this signature:
    ```python
    def custom_parser(file_path: Path, **kwargs) -> Iterator[pd.DataFrame]:
        # Your parsing logic
        yield dataframe
    ```
    Any exceptions raised by your function will be caught and handled according to the error handling configuration (explained below).

---

### 🚨 Error Handling for `sharepoint_files`

The SharePoint files resource includes robust error handling capabilities to manage file processing failures gracefully.
This is added since el-fmk version `0.7.8`.

#### How Error Handling Works

When a file fails to process (e.g., corrupted file, parsing error), the framework allows automatically:

1. **Upload the problematic file** to a dedicated error folder in SharePoint
2. **Create an error log** with detailed information about the failure
3. **Optionally delete** the original file from the source folder
4. **Continue processing** other files without failing the entire pipeline

#### Error Handling Configuration

| Parameter | Default | Description |
|-----------|---------|-------------|
| `upload_error_files` | `false` | Enable automatic upload of error files to SharePoint error folder |
| `error_folder_name` | `error` | Name of the subfolder where error files will be uploaded |
| `delete_original_error_files` | `true` | Delete the original file after uploading to error folder |

#### Error Folder Structure

Error files are uploaded to a subfolder parallel to the original folder:

```text
Original folder: /General/EL_FMK_TEST
Error folder:    /General/EL_FMK_TEST/error
```

#### Error File Naming Convention

When a file fails processing, two files are created in the error folder:

- **Error file copy**: `YYYYMMDDHHmmss_ERROR_<original_filename>`
- **Error log**: `YYYYMMDDHHmmss_ERROR_<original_filename_stem>_log.json`


#### Behavior Based on Configuration

##### Error Handling Enabled (`upload_error_files: true`)

```yaml
sharepoint_files:
  - table_name: my_table
    folder_path: General/EL_FMK_TEST
    file_name_startswith: data
    file_type: excel
    upload_error_files: true        # Enable error handling
    error_folder_name: failed_files # Custom error folder name
    delete_original_error_files: true
```

**When a file fails:**

1. Original file is copied to `/General/EL_FMK_TEST/failed_files/`
2. Error log JSON is created in the same folder
3. Original file is deleted from source folder (if `delete_original_error_files: true`)
4. Pipeline continues processing other files
5. Pipeline completes successfully

##### Error Handling Disabled (`upload_error_files: false` - Default)

```yaml
sharepoint_files:
  - table_name: my_table
    folder_path: General/EL_FMK_TEST
    file_name_startswith: data
    file_type: excel
    upload_error_files: false  # Default - error handling disabled
```

**When a file fails:**

1. Error is logged
2. Pipeline execution stops immediately
3. No files are archived or processed further
4. Pipeline fails with error details

#### Error Log JSON Format

```json
{
  "file_name": "corrupted_file.xlsx",
  "error_message": "Excel file format cannot be determined...",
  "error_type": "BadZipFile",
  "timestamp": "2024-11-25T10:30:45.123456+00:00",
  "file_size": 45678,
  "last_modified": "2024-11-24T15:20:30Z"
}
```

!!! warning "Archive and Error Handling Interaction"
    - If `upload_error_files: true` and `delete_original_error_files: true`, the file is **deleted** from source folder and **not archived**
    - If `upload_error_files: true` and `delete_original_error_files: false`, the file remains in source folder and will be **archived** according to `archive_after_load` config after pipeline completion

---

## 📋 resource_name: sharepoint_list

Use this resource to extract rows from a [SharePoint List](https://support.microsoft.com/en-us/office/introduction-to-lists-0a1c3ace-def0-44af-b225-cfa8d92c52d7).

### 🧾 sharepoint_list configs

| Field            | Required | Description                                                                                  |
| ---------------- | -------- | -------------------------------------------------------------------------------------------- |
| `name`           | ❌        | Unique resource name. Default: same as `table_name`. Allows multiple resources with the same `table_name` |
| `table_name`     | ✅        | Logical name for the extracted table                                                         |
| `list_title`     | ✅        | Name of the SharePoint list to extract data from                                             |
| `select`         | ❌        | Comma-separated string of column names to select. If not provided, all columns are retrieved |
| `limit`          | ❌        | Maximum number of rows to extract. If not set, all rows are extracted                        |
| `is_incremental` | ❌        | Default to `false`, set to `true` to enable incremental load. **Not supported yet**—will raise error if enabled  |
| `if_apply_str_to_all_columns` | ❌ | Cast all columns to `str` (default: `false`). Available since el-fmk `1.0.1` |

---

## 🗂️ resource_name: sharepoint_copy_files

This resource copies files (as is) from a SharePoint folder to the destination without parsing.

### 📝 sharepoint_copy_files configs

| Field | Description |
|-------|-------------|
| `name` | Unique resource name. Default: same as `table_name`. Allows multiple resources with the same `table_name` |
| `table_name` | Logical name for the extracted table |
| `folder_path` | Path to the SharePoint folder |
| `file_name_startswith` | Prefix to match file names |
| `pattern` | Regex to match file names (default: `.*`) |
| `archive_after_load` | Archive file post-load (default: `true`) |
| `archive_folder_name` | Archive folder name (default: `archive`) |
| `limit` | Max number of rows to extract (default: no limit) |
| `file_size_limit` | Max file size (default: 100 MB) |
| `is_file_incremental` | When `true`, only files with a modification time newer than the last load are processed (incremental by file modification time); when `false` (default), all matching files are processed on every run. Files skipped by the incremental filter are logged. |


## 🗃️ Destination

For destination setup, refer to the [Destination Configuration Guide](../destination.md).

---

## ✅ Example YAML Config

### sharepoint_files example

```yaml title="el/sharepoint_files.yml"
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

        - table_name: sharepoint_sav
          folder_path: General/el_framework_test
          pattern: ".*[.]sav"
          file_name_startswith: "IACS"
          file_type: sav
          archive_after_load: false
          is_file_incremental: false
          pandas_kwargs: {"metadataonly": false, "chunksize": 100000}

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
      confidentiality_tag: c3
      schema_contract: add_new_column
```

### sharepoint_list example

```yaml title="el/sharepoint_list.yml"
auto_compile_prod_from_stage_target: true
stage:
  sources:
    sharepoint:
      credentials:
        site_id: bd005368-66a1-4422-84fa-d886116239b1
        tenant_id: d852d5cd-724c-4128-8812-ffa5db3f8507
        client_id: "{{EL-MFG-STG--TEST-SHAREPOINT-ELT-CLIENT-ID}}"
        client_secret: "{{EL-MFG-STG--TEST-SHAREPOINT-ELT-CLIENT-SECRET}}"

      sharepoint_list:
        - table_name: "test_list_table"
          list_title: "test_list"
          select: "Title,ins"
        
  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict

```

### sharepoint_copy_files example

```yaml title="el/sharepoint_copy_files.yml"
auto_compile_prod_from_stage_target: true
stage:
  sources:
    sharepoint:
      credentials:
        site_id: bd005368-66a1-4422-84fa-d886116239b1
        tenant_id: d852d5cd-724c-4128-8812-ffa5db3f8507
        client_id: "{{EL-MFG-STG--TEST-SHAREPOINT-ELT-CLIENT-ID}}"
        client_secret: "{{EL-MFG-STG--TEST-SHAREPOINT-ELT-CLIENT-SECRET}}"

      sharepoint_copy_files:
      - table_name: test_data
        folder_path: "General/el_framework_test"
        file_name_startswith: ST_USER
        pattern: .*
        archive_after_load: true
        
  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
```

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../../elt_introduction.md).
- [EL Introduction](../introduction.md) — how Extract-and-Load works
- [Config YML file explained](../yaml_config_file_explained.md) — how every source is configured
- [Supported sources — Summary](./summary.md) — the full connector list
