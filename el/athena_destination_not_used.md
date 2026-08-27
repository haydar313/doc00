
For Snowflake SA, its lakehouse projects is using global architecture. 

However, RECOF/SPED projects uses different overall architecture which requires Athena as a destination.


## RECOF/SPED Architecture

![image](./images/RECOF_SPED%20Arquitecture.jpg)


## Athena Destination

To use Athena as a destination, the difference is only in the configuration of the destination. The rest is the same as the global architecture. 

### Configuration

Under `destination.athena` section, you will define the following:

- **credentials**: A dictionary,  should contain the key: `region_name`.
- **table_format**: The table format, default to `None` (as raw parquet). Possible values are:

    - `iceberg`: The extracted files will be in format iceberg. `_iceberg` suffix will be added to table_name.

- **write_disposition**: The write disposition. Possible values are:

    - `append`: The extracted data will be appended to the destination. default value. For file system destination, it is the only supported value.
    - `replace`: The extracted data will replace the existing data in the destination.

- **schema_contract**: The schema contract. Possible values are:

    - `fail`: The schema contract will be enforced. If the schema contract is not met, the EL job will fail.
    - `add_new_column`: The schema contract will be partially enforced. If the schema contract is not met, only add the new column is allowed. In case of dropping columns, the missing columns will be added with null values.
    - `sync_all_columns`: If the schema contract is not met, the EL job will sync all columns.

- **athena_work_group**: The work group to use for the Athena query. Default to `None`.
- **aws_data_catalog**: The AWS data catalog to use. Default to `awsdatacatalog`.

- **region_code**: The region code of the destination. 
- **application_data_source_code**: The application data source code. 
- **business_domain_code**: the business domain code.
- **confidentiality_tag**: is the confidentiality tag of the extracted data.

- **bucket_url**: The bucket URL to use. Default to `None`. Will be calculated based on the `region_code`, `application_data_source_code`, `business_domain_code` and `confidentiality_tag` as below:

    - AWS: `s3://<landingzone_bucket_name>_[-pi|c3]/<domain_code>/<application_data_source_code >/<el_yml_config_file_name>/<table_name>`

- **query_result_bucket**: The bucket to store the query result. Will be `bucket_url` + `"query_result_bucket/"` if not provided.

---


## Example

```yaml title="el/extraction.yml"
auto_compile_prod_from_stage_target: False
stage:
  sources:
    data_generator:
      faker:
        - table_name: athena_faker
          number_of_records: 10
          column_names:
            - name
            - address
            - country
  
 
  destination:
    athena:
      credentials: {"region_name": "us-east-1"}
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: sa
      application_data_source_code: el_test
      business_domain_code: training
      table_format: iceberg
      write_disposition: append
      schema_contract: sync_all_columns

```

---
