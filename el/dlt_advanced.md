
## 🚀 Advanced Usage of DLT

This guide introduces more advanced usage of the DLT framework. It assumes you’re already familiar with the **basics of DLT**. If not, please start with the [DLT Official Documentation](https://dlthub.com/docs/reference/explainers/how-dlt-works).

---

## 💡 Adding Resource Hints

The **EL Framework** supports **resource hints** to give additional context about your data. These hints help DLT better understand and process resources.

Under the hood, the EL framework applies them using:

```python
DltResource.apply_hints(**resource_hint)
```

You can specify resource hints in your configuration under the `resource_hint` parameter of a source.  
Example:

```yaml hl_lines="5 6 7 8" title="el/extraction.yml"

auto_compile_prod_from_stage_target: False
stage:
  sources:
    data_generator:
      resource_hint:
        columns:
          name:
            data_type: text

      faker:
        - table_name: dummy_test_table
          number_of_records: 10
          column_names:
            - name
            - address
            - country
 
  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
```

In this example, the `name` column is explicitly hinted to be of `text` type, which allows the framework to handle it correctly even if it's dynamically generated.

!!! warning "Use the original source column names (case-sensitive)"
    `resource_hint` column keys must be the **original database column names**, exactly as the source exposes them — *before* DLT normalizes names to `snake_case`. DLT's `apply_hints` matches keys against the reflected source columns and **silently drops** any key that doesn't match. It only logs a warning:

    ```
    Resource columns ['t_stmp_upd'] ... do not match any reflected source
    columns and will be ignored. ... Use the original database column names
    in apply_hints.
    ```

    This matters most for **SQL Server** (`mssql+pymssql`), where columns are reflected in **UPPERCASE**. For example, to pin a `DATETIME` column to a timezone-naive type, the key must be uppercase:

    ```yaml
    resource_hint:
      columns:
        T_STMP_UPD:          # UPPERCASE — matches the reflected SQL Server column
          data_type: timestamp
          timezone: false
    ```

    Using `t_stmp_upd` (lowercase) would be dropped, and the column falls back to DLT's default. For timestamps that default is `tz="UTC"` (tz-aware), which can make an **incremental cursor** value tz-aware and trigger the SQL Server conversion error `241` (*Conversion failed when converting date and/or time from character string*) on the next run.

!!! tip "DLT Resource"
    Learn more about `DltResource` and how it works in the [DLT Resource documentation](https://dlthub.com/docs/general-usage/resource).

!!! warning "Bug on schema contract file name"
    For some reason, the schema contract file name is not being generated correctly when using resource hints. This is a known issue and is being investigated.  
    As a workaround, you can manually rename the schema contract file after it is generated.

---

## 🧩 Create a Custom DLT Source

Want to integrate a source that’s not supported out of the box?  
You can define your own!

👉 See the [Custom Source Guide](./sources/custom_source.md) for step-by-step instructions on how to build and register your own DLT source.

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../elt_introduction.md).
- [EL Introduction](./introduction.md) — how Extract-and-Load works
- [Config YML file explained](./yaml_config_file_explained.md) — where `resource_hint` is set
- [Pipeline state](./pipeline_state.md) — state and incremental behavior
