
# 📁 Filesystem Source in EL Framework

The **filesystem source** enables seamless loading of files from remote storage such as **AWS S3**, **Azure Blob Storage**, and **SFTP** servers. It supports the following file types:

✅ Csv  
✅ Parquet  
✅ Excel  
✅ Compressed JSON  
✅ Sav  
✅ Dat (fixed-width)  
...

---

## 🔐 Credentials Setup

### 🪣 S3 

To know more about how to setup S3 source connection, see [**s3_standalone_to_dlt_azure**](s3_standalone_to_dlt_azure.md) and [**s3_standalone_to_dlt_aws**](s3_standalone_to_dlt_aws.md)

### 🟦 Azure Blob Storage

```yaml hl_lines="5 6 7 8"
stage:
  sources:
    filesystem:
      credentials:
        azure_storage_account_name: adlgen2baprod
        azure_storage_client_id: "{{EL-ICT-STG--EL-FRAMEWORK-TEST-XF-ADLS-CLIENT-ID}}" 
        azure_storage_client_secret: "{{EL-ICT-STG--EL-FRAMEWORK-TEST-XF-ADLS-CLIENT-SECRET}}" 
        azure_storage_tenant_id: "{{EL-ICT-STG--EL-FRAMEWORK-TEST-XF-ADLS-PRINCIPAL-ID}}" 
```

---

### 🟨 SFTP (e.g., MTS2)

```yaml hl_lines="5 6"
stage:
  sources:
    filesystem:
      credentials:
        sftp_username: "{{EL-ICT-STG--EL-FRAMEWORK-TEST-SFTP_USERNAME}}"
        sftp_password: "{{EL-ICT-STG--EL-FRAMEWORK-TEST-SFTP_PASSWORD}}"
```

> 📌 **MTS2** is a Stellantis-provided gateway for secure SFTP exchanges between internal applications and external partners. See [MTS2 Guide (PDF)](MTS2_user_guide_sftp_-_version_partenairex.pdf) or [GIFT Portal](https://gift.inetpsa.com/en/help/).

For various authentication methods to SFTP, refer to: [DLT - Cloud storage and filesystem - SFTP](https://dlthub.com/docs/dlt-ecosystem/destinations/filesystem#sftp)


In case of need to use keyfile for accessing SFTP server, refer to [Keyfile Management](../airflow_mode.md#keyfile-management) for more details.

---

## 🧾 Resources

### 🔍 `parse_files`

Used for parsing and loading file data.

#### ✅ Supported Options

| Field | Description |
|-------|-------------|
| `name` | Unique resource name. Default: same as `table_name`. Allows multiple resources with the same `table_name` |
| `table_name` | Logical table name for extracted data |
| `bucket_url` | Full URL to the folder/bucket, must endswith `/` |
| `file_pattern` | Regex pattern to select matching files, recommand to include `^` for start of the file name |
| `is_nested_folder` | Optional, default to `false`. When `true`, recurse into subfolders under `bucket_url` instead of reading only the top level |
| `folder_path_pattern` | Optional (since `1.0.0`), regex matched against the relative **folder** path under `bucket_url` to filter which subfolders are read. Requires `is_nested_folder: true`. See [Filtering nested folders](#filtering-nested-folders) |
| `file_type` | csv \| parquet \| excel \| compressed_json \| sav \| dat |
| `parse_kwargs` (for `dat`) | Fixed-width `.dat` files (e.g. SAP table dumps) are read with `pandas.read_fwf`. Supply the column layout via `parse_kwargs`: `colspecs` (list of `[start, end]` pairs, end-exclusive) or `widths`, plus `names` for the column names. Defaults to `header=None` and `keep_default_na=False` (both overridable), and honours `chunksize` |
| `is_incremental` | Optional, Track content-based incremental load, default to `false`, this is rarely used in most cases |
| `is_file_incremental` | Optional, Based on file modification time to process only new files, default to `false` |
| `cursor_field` | Optional, used with `is_incremental` |
| `parse_kwargs` | Optional, Kwargs dictionary passed to parse function |
| `if_only_latest_group` | Optional, Process only latest files based on filename timestamp, recommanded for full exaction files. Files outside the latest group are archived as skipped. See [Datetime group filtering](#datetime-group-filtering) |
| `if_only_earliest_group` | Optional (since `1.1.0`), default `false`. Process only the **earliest** group instead of the latest, so each run takes the oldest pending group. Files outside the earliest group are left in place for a later run. Cannot be combined with `if_only_latest_group`. See [Datetime group filtering](#datetime-group-filtering) |
| `if_only_current_date` | Optional (since `1.0.1`), default `false`. Process only files whose filename timestamp falls on the Airflow execution date. See [Datetime group filtering](#datetime-group-filtering) |
| `latest_group_datetime_format` | Optional, used with `if_only_latest_group`, `if_only_earliest_group` or `if_only_current_date`, Timestamp format in file name (`"%Y%m%d%H%M%S"`) |
| `archive_after_process` | Optional, default to `false`, Move files to archive after processing |
| `is_file_mandatory` | Optional, when `true` will raise error if missing files, default to `false` |
| `if_skip_empty_file` | Optional, default to `true`, empty file (0 byte) will be skipped |
| `files_per_page` | Optional, Batch processing size for number of files (default: 100) |
| `if_add_technical_columns` | Optional, default to `False`, add technical columns `_file_name` |
| `limit` | Optional, default to `None`, limit number of files to process. When set, `archive_after_process` must be set to `true` |
| `dlt_project_aws_role_arn` | Optional, dlt_project_aws_role_arn to use, it will set as env_var `DLT_PROJECT_AWS_ROLE_ARN` |
| `dlt_project_aws_external_id` | Optional, dlt_project_aws_external_id to use, it will set as env_var `DLT_PROJECT_AWS_EXTERNAL_ID` |


!!! tip "Use latest group filtering"
    If the source system sends full snapshots, use `if_only_latest_group: true` with an appropriate `latest_group_datetime_format`.

---

### 📤 `copy_files`

Used to copy files without parsing.

#### ✅ Supported Options

| Field | Description |
|-------|-------------|
| `name` | Unique resource name. Default: same as `table_name`. Allows multiple resources with the same `table_name` |
| `table_name` | Logical table name |
| `bucket_url` | Full URL to the folder/bucket, must endswith `/` |
| `file_pattern` | Regex pattern to select matching files, recommand to include `^` for start of the file name |
| `destination_cloud` | Optional, `azure` or `aws` (default set automatically based on landingzone location), for `el out` to sftp, set to `sftp` |
| `chunk_size` | Optional, Chunksize for file copy when cross clouds, Defaults to `1024 * 1024` (1MB) |
| `copy_max_workers` | Optional (since `1.0.3`), default `1` (serial). Number of files copied in parallel per page. Cross-cloud copies (e.g. S3 → ADLS) are latency-bound, so raising this (e.g. `10`–`20`) can speed up large file counts substantially. `1` keeps the original serial behaviour. See [Parallel copy](#parallel-copy) |
| `file_content_hash_check` | Optional, file hash check after copy, default to `false`, only usefully during development phase, not for production |
| `delete_after_copy` | Optional, Clean up files after copy, default to `false` |
| `archive_after_process` | Optional, Archive post-copy, default to `false` |
| `archive_convention_layer` | Optional, Archive file naming convention standard, `landingzone` or `raw_layer`, default to `raw_layer` |
| `is_nested_folder` | Optional, Flag if bucket has nested folders, default to `false`, when `true` recursive copy for all subfolders |
| `folder_path_pattern` | Optional (since `1.0.0`), regex matched against the relative **folder** path under `bucket_url` to filter which subfolders are copied. Requires `is_nested_folder: true`. See [Filtering nested folders](#filtering-nested-folders) |
| `copy_file_prefix` | Optional, Prefix to add to output file |
| `copy_file_suffix` | Optional, Suffix to add to output file if `if_add_suffix` is set to `true`, default `_{year}{month}{day}{hour}{minute}{second}`, datetime comes from `AIRFLOW_CTX_EXECUTION_DATE` |
| `if_add_suffix` | Optional, Append suffix to output filename, default to `false`, when `true` default suffix with timestamp will be added |
| `is_file_incremental` | Optional, Based on file modification time to process only new files, default to `false` |
| `tolerate_lz_archive_rename` | Optional, default `false`. Rename-aware copy of **non-C3/PI** files from the **prod** landing zone into **stage** (for parallel ingestion testing) that survives the prod LZ→RL in-place rename. Requires `is_file_incremental: true`. See [Rename-aware copy mode](#rename-aware-copy-mode) |
| `source_raw_layer_archive` | Optional, default `false`. Copy **C3/PI** files — which are *not* kept in the landing zone — from the **prod raw-data-layer date-partitioned archive** into **stage** (for parallel ingestion testing). Requires `is_file_incremental: true`; mutually exclusive with `tolerate_lz_archive_rename`. See [Raw-layer archive copy mode for C3 and PI](#raw-layer-archive-copy-mode-for-c3-and-pi) |
| `uncompress_method` | Optional, default `None`. Decompress each file while copying: `gzip`, `bz2`, `xz`, or `zip`. Single-stream codecs (`gzip`/`bz2`/`xz`) write one output with the compression extension stripped (`data.csv.gz` → `data.csv`); `zip` extracts every member (1 source → N output files). Cannot be combined with `file_content_hash_check`. See [Uncompress on copy](#uncompress-on-copy) |
| `if_only_latest_group` | Optional, Process only the latest files based on filename timestamp, recommanded for full extraction files. Files outside the latest group are archived as skipped. See [Datetime group filtering](#datetime-group-filtering) |
| `if_only_earliest_group` | Optional (since `1.1.0`), default `false`. Process only the **earliest** group instead of the latest, so each run takes the oldest pending group. Files outside the earliest group are left in place for a later run. Cannot be combined with `if_only_latest_group`. See [Datetime group filtering](#datetime-group-filtering) |
| `if_only_current_date` | Optional (since `1.0.1`), default `false`. Process only files whose filename timestamp falls on the Airflow execution date. See [Datetime group filtering](#datetime-group-filtering) |
| `latest_group_datetime_format` | Optional, used with `if_only_latest_group`, `if_only_earliest_group` or `if_only_current_date`, Timestamp format in file name (`"%Y%m%d%H%M%S"`) |
| `is_file_mandatory` | Optional, when `true` will raise error if missing files, default to `false` |
| `if_skip_empty_file` | Optional, default to `true`, empty file (0 byte) will be skipped |
| `limit` | Optional, default to `None`, limit number of files to process. When set, either `delete_after_copy` or `archive_after_process` must be set to `true` |
| `files_per_page` | Optional, Batch processing size for number of files (default: 100) |
| `dlt_project_aws_role_arn` | Optional, dlt_project_aws_role_arn to use, it will set as env_var `DLT_PROJECT_AWS_ROLE_ARN` |
| `dlt_project_aws_external_id` | Optional, dlt_project_aws_external_id to use, it will set as env_var `DLT_PROJECT_AWS_EXTERNAL_ID` |

---

### 🕒 Datetime group filtering

Three options select files by the **timestamp in the file name** rather than by file modification time. They work the same way for `parse_files` and `copy_files`, and all of them require `latest_group_datetime_format` plus a `file_pattern` with **exactly one capture group** — the group must capture the timestamp:

```yaml
file_pattern: "^(\\d{8})_sales.*[.]csv$"   # captures 20240116 from 20240116_sales.csv
latest_group_datetime_format: "%Y%m%d"     # how to parse what the group captured
```

Files whose captured timestamp is identical form one **group**, so a source that delivers several files per run (e.g. `20240116_sales_a.csv`, `20240116_sales_b.csv`) keeps them together — a group is never split.

| Option | Since | Keeps | Files outside the selection |
|--------|-------|-------|------------------------------|
| `if_only_latest_group` | | The **newest** group | Archived with a `_skipped` suffix — they are stale and never processed |
| `if_only_earliest_group` | `1.1.0` | The **oldest** group | **Left in place** — they are newer and still due, so a later run picks them up |
| `if_only_current_date` | `1.0.1` | Files dated on the **Airflow execution date** | Left in place, not archived |

`if_only_latest_group` and `if_only_earliest_group` select opposite ends of the same grouping, so **enabling both fails config validation**. Either one may be combined with `if_only_current_date`, which filters to the execution date first and then selects within what remains.

Both group options require `archive_after_process: true` and `is_file_incremental: false`. Archiving is what makes the selection advance: without it, the same group would be re-selected on every run.

#### ✅ Latest vs earliest

Use `if_only_latest_group` when the source sends **full snapshots** and only the newest one matters — older snapshots are redundant, so archiving them as skipped is exactly right.

Use `if_only_earliest_group` when each delivery must be processed **in chronological order**, one per run (e.g. incremental deltas that must be applied in sequence). Each run takes the oldest pending group and leaves the rest untouched:

```
run 1: 20240101_delta.csv  <- processed + archived
       20240102_delta.csv  <- left in place
       20240103_delta.csv  <- left in place

run 2: 20240102_delta.csv  <- processed + archived
       20240103_delta.csv  <- left in place
```

```yaml title="el/adls_earliest_group.yml" hl_lines="8 9 10"
stage:
  sources:
    filesystem:
      parse_files:
        - table_name: sales_delta
          file_type: csv
          bucket_url: "az://labusers/sales/"
          file_pattern: "^(\\d{8})_delta.*[.]csv$"
          if_only_earliest_group: true
          latest_group_datetime_format: "%Y%m%d"
          archive_after_process: true
```

!!! warning "Earliest needs one run per group"
    `if_only_earliest_group` processes a **single** group per run, so a backlog of *N* groups needs *N* runs to drain. If you need to catch up faster, trigger the DAG repeatedly or use `if_only_latest_group` when the older groups are not actually needed.

#### 🗓️ `if_only_current_date`

`if_only_current_date` keeps only files whose captured date equals the **Airflow execution date** (`AIRFLOW_CTX_EXECUTION_DATE`); files dated earlier or later are skipped and left in place. When `AIRFLOW_CTX_EXECUTION_DATE` is unset — for example in local mode — it falls back to the current date and logs a warning.

---

### 🌲 Filtering nested folders

When `bucket_url` contains subfolders, set `is_nested_folder: true` to recurse into them. By default **every** subfolder is read; use `folder_path_pattern` to restrict the read to folders whose path matches a regex. It works the same way for both `parse_files` and `copy_files`, and is available since **`1.0.0`**.

The regex is matched (via `re.search`, so it is *not* anchored unless you add `^`/`$`) against the **relative folder path** of each file, computed under `bucket_url` and always ending with a trailing `/`. The file name itself is **not** part of this match — that is still handled by `file_pattern`. A file is kept only when both its folder matches `folder_path_pattern` **and** its name matches `file_pattern`.

| Constraint | Behaviour |
|------------|-----------|
| `folder_path_pattern` set, `is_nested_folder` not `true` | `python -m el_fmk check` fails: `folder_path_pattern requires is_nested_folder=True` |
| Invalid regex | Config validation fails: `Invalid folder_path_pattern '<value>': <error>` |
| `folder_path_pattern` unset | All subfolders are read (default) |

#### ✅ Example: read only matching subfolders

```yaml title="el/adls_nested_parse.yml" hl_lines="9 10"
stage:
  sources:
    filesystem:
      parse_files:
        - table_name: team_reports
          file_type: csv
          bucket_url: "az://labusers/reports/"
          file_pattern: "^.*[.]csv$"
          is_nested_folder: true
          folder_path_pattern: "^team_a/.*/$"   # only folders under team_a/
```

!!! tip "Exclude rather than include"
    `folder_path_pattern` is a plain regex, so you can also use a negative lookahead to **skip** specific folders, e.g. `folder_path_pattern: "^(?!.*databricks).*$"` reads every nested folder except those whose path contains `databricks`.

---

### 🔁 Rename-aware copy mode

This mode supports a specific testing pattern: copying files from the **prod** landing zone into the **stage** landing zone, so a stage pipeline can be exercised against the *same real files* that prod ingests — a parallel test of stage vs prod ingestion — instead of waiting for a separate stage delivery. The source account is the prod landing zone (set via `credentials.azure_storage_account_name`, the destination is the stage landing zone.

Because the copy reads from the prod landing zone while prod is actively processing the same file, it races against the prod `dbt-fmk` **LZ→RL** step. That step renames the source file **in place**, wrapping its name with a date prefix and an ingestion-timestamp suffix — so a plain `file_pattern` no longer matches and the file is silently lost from the test:

```text
fresh (not yet ingested):
  ROAR_Opt_Outs_EE.csv_20260522081820

after LZ→RL ingests it (same folder, renamed in place):
  20260522_ROAR_Opt_Outs_EE.csv_20260522081820_20260522145932
  └─date─┘ └──────── original name ───────────┘ └─ ingest ts ─┘
```

Setting `tolerate_lz_archive_rename: true` lets `copy_files` capture the file whether or not it has already been ingested, **without** sweeping up the multi-month history the landing zone keeps. Selection is two-phase, by file-name shape:

- **Phase 1 — fresh-first (primary path):** copy files matching `file_pattern` whose name is **not** an archive wrapper (`^\d{8}_.*_\d{14}$`). These are un-ingested and already correctly named, so they are copied as-is. Rejecting the wrapper shape excludes the whole wrapped history by construction.
- **Phase 2 — archive fallback:** only when Phase 1 finds nothing (or a fresh file vanishes between list and copy), fall back to the wrapped file whose **de-archived** core matches `file_pattern`, and copy it back under its **original** name. Recency is bounded by the `modification_date` incremental.

!!! warning "`is_file_incremental: true` is required"
    The mode uses the `modification_date` incremental as its watermark, so `is_file_incremental: true` must be set **explicitly** — it is never enabled implicitly, and the two flags are independent inputs. `python -m el_fmk check` fails with a clear, actionable message when the flag is on but `is_file_incremental` is not.

!!! info "First run is seeded, not back-filled"
    On a first run there is no established watermark. If the archive fallback fires, instead of copying the entire wrapped history it copies **only the most recently modified wrapped file** and advances the watermark to it, so the older history stays below the watermark on every subsequent run. A genuinely fresh file present on the first run is still copied normally via Phase 1.

!!! note "Why `modification_date`"
    The LZ→RL rename **preserves** the blob's last-modified time, so `modification_date` reliably tracks when the file actually arrived — not when it was renamed. A file copied while fresh is therefore not re-copied when it later appears wrapped. `file_content_hash_check` stays an independent, optional post-copy integrity check (not a dedup) with no coupling to this flag.

#### ✅ Example: prod LZ → stage LZ

```yaml title="el/azure_copy_file_prod.yml" hl_lines="11 12"
auto_compile_prod_from_stage_target: True
stage:
  sources:
    filesystem:
      credentials:
        azure_storage_account_name: landingzonestla   # prod LZ (RBAC granted at K8s level)
      copy_files:
        - table_name: TestPK-EF
          bucket_url: "az://eflandingzone/test/framework_test_ef/TestPK-EF/"
          file_pattern: "^TestPK-EF.*[.]csv.*"
          tolerate_lz_archive_rename: True
          is_file_incremental: True          # REQUIRED with the flag

  destination:
    filesystem:
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ef
      application_data_source_code: test
      business_domain_code: ict
```

!!! tip "Cross-account, same container name"
    Prod and stage landing zones often share a container name (e.g. `eflandingzone`) across two different storage accounts. `copy_files` compares the underlying storage account (not just the `az://<container>` URL) and streams the file between accounts, so the source override (`azure_storage_account_name`) works as expected.

---

### 🗄️ Raw-layer archive copy mode for C3 and PI

`tolerate_lz_archive_rename` covers the common case, but **C3 and PI** datasets are **not kept in the landing zone** — once ingested they live only in the **raw data layer**, under a confidentiality-specific container, in a **date-partitioned archive** subtree. To run the same parallel stage-vs-prod test for a C3/PI dataset, set `source_raw_layer_archive: true`: it copies the current file from the **prod raw-layer archive** back into the **stage landing zone** (under its original landing-zone name) so the stage LZ→RL re-ingests it alongside prod.

A real source file looks like this:

```text
container/blob : crm-c3                       # {business_domain_code}-{confidentiality_tag}
path           : data/raw/ef/ccdb/ST_CCDB_SF_FINAL_HISTORY/archive/2026/06/18/
file           : ccdb_sf_final_history.csv_18062026103056_20260619071723
                 └──── original LZ name ─────┘ └─ land ts ─┘ └ RL-ingest ts ┘
```

Point `bucket_url` at the **raw-layer table base folder** — the parent of `archive/` (the last segment is the ST table name). You provide only `bucket_url` + `file_pattern`; the framework handles the `archive/{YYYY}/{MM}/{DD}/` partitions beneath it.

**Listing — watermark-bounded date-folder descent.** The archive can span *years*, so the source does not list the whole tree. It descends the index and only lists the partitions that can hold new files: keep year folders `>= watermark.year`; under each, keep months `>= watermark.month` in the watermark's own year and **all** months in later years; then list each surviving month. Because the bounds are inclusive, crossing into a new month/year is always covered. Typically this is ~3 cheap listing calls scanning the current month, regardless of how many years sit behind it.

**De-archive — recover the original landing-zone name.** The destination name strips **only** the trailing RL-ingest suffix the archive step appended (`^(.+)_\d{14}$`, group 1), **keeping** the file's own land timestamp, so the stage LZ→RL sees it exactly as the original arrival:

```text
ccdb_sf_final_history.csv_18062026103056_20260619071723   (RL archive)
→ ccdb_sf_final_history.csv_18062026103056                (lands in stage LZ)
```

!!! warning "`is_file_incremental: true` is required; mutually exclusive with `tolerate_lz_archive_rename`"
    The mode uses the `modification_date` incremental both as the descent's lower bound and as the per-file recency filter, so `is_file_incremental: true` must be set **explicitly** — `python -m el_fmk check` fails otherwise. Enable **exactly one** of `source_raw_layer_archive` / `tolerate_lz_archive_rename` per table.

!!! info "First run is seeded, not back-filled"
    On a first run there is no watermark to bound the descent. Instead the source **max-descends** to the newest year/month partition and copies **only the most recently modified matching file**, advancing the watermark to it — so the multi-year history stays below the watermark on every subsequent run.


#### ✅ Example: prod raw-layer archive → stage LZ (C3)

```yaml title="el/azure_copy_rl_archive_to_stage.yml" hl_lines="11 12"
auto_compile_prod_from_stage_target: False
stage:
  sources:
    filesystem:
      credentials:
        azure_storage_account_name: landingzonestla   # prod account (RBAC granted at K8s level)
      copy_files:
        - table_name: ccdb_sf_final_history
          # base folder = parent of archive/ (the ST table folder), ending in /
          bucket_url: "az://crm-c3/data/raw/ef/ccdb/ST_CCDB_SF_FINAL_HISTORY/"
          file_pattern: "^ccdb_sf_final_history.*"   # matched against the de-archived name
          source_raw_layer_archive: True
          is_file_incremental: True                  # REQUIRED with the flag

  destination:
    filesystem:
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ef
      application_data_source_code: ccdb
      business_domain_code: crm
      confidentiality_tag: c3                         # lands in the C3 stage LZ container
```

!!! tip "Destination container is built from the destination block"
    The stage landing-zone path is built from the **destination block** (`region_code` / `application_data_source_code` / `confidentiality_tag`), not from a `DLT_BUCKET_URL` env var — the framework overwrites that env var with the path it computes. For a C3 file, add `confidentiality_tag: c3` so it lands in the `…-c3` landing-zone container.

---

### 🗜️ Uncompress on copy

Set `uncompress_method` to decompress files **while** they are copied, so the destination holds the uncompressed content instead of the compressed archive. The file is streamed through the decompressor (the native same-filesystem server-side copy is bypassed, since that would copy the raw compressed bytes).

| Method | Behaviour | Destination name |
|--------|-----------|------------------|
| `gzip` | Single-stream, 1 source → 1 output | extension stripped: `data.csv.gz` → `data.csv` |
| `bz2`  | Single-stream, 1 source → 1 output | extension stripped: `data.csv.bz2` → `data.csv` |
| `xz`   | Single-stream, 1 source → 1 output | extension stripped: `data.csv.xz` → `data.csv` |
| `zip`  | Multi-member, 1 source → **N** outputs | each archive member is extracted under its own name (internal folders are flattened to the file name) |

`copy_file_prefix` / `copy_file_suffix` still apply to the resulting name(s). `delete_after_copy` and `archive_after_process` continue to act on the **original source** file once all outputs are written.

!!! warning "Incompatible with `file_content_hash_check`"
    The hash check compares the source against the destination; after uncompressing, the destination content differs from the source, so the check can never pass. `python -m el_fmk check` fails fast if both are set.

#### ✅ Example: gzip landing-zone files, uncompressed on copy

```yaml title="el/azure_copy_uncompress.yml" hl_lines="9"
stage:
  sources:
    filesystem:
      copy_files:
        - table_name: daily_export
          bucket_url: "az://eflandingzone/test/daily_export/"
          file_pattern: "^daily_export.*[.]csv[.]gz$"
          uncompress_method: gzip          # data.csv.gz → data.csv at the destination
```

---

### Parallel copy

Cross-cloud copies (e.g. S3 → ADLS) are **latency-bound**: each file involves several sequential round-trips between the two clouds, and by default `copy_files` copies one file at a time. For large file counts this can take many hours.

Set `copy_max_workers` above `1` to copy files concurrently. Each page of files is fanned out across a thread pool, so throughput scales with the number of workers until cloud-side rate limits are hit. Values of `10`–`20` are a good starting point for bulk migrations.

```yaml title="el/azure_copy_parallel.yml" hl_lines="7"
stage:
  sources:
    filesystem:
      copy_files:
        - table_name: bulk_export
          bucket_url: "s3://my-bucket/exports/"
          copy_max_workers: 16          # copy up to 16 files in parallel (default 1 = serial)
          file_pattern: "^export.*[.]parquet$"
```

!!! note "Backward compatible & fail-safe"
    `copy_max_workers: 1` (the default) keeps the original serial behaviour exactly. With more workers, copies still fail fast on the first error and the incremental watermark only advances for fully-copied pages, so a partial failure never silently skips files on a rerun.

---

## 🧠 When to Use Which?

| File Type        | Snowflake COPY INTO Supported | parse_files | copy_files | Recommended |
|------------------|-------------------------------|-------------|------------|-------------|
| CSV              | ✅                            | ✅          | ✅         | `parse_files` if schema control needed; else `copy_files` |
| Parquet          | ✅                            | ✅          | ✅         | `copy_files` |
| Excel            | ❌                            | ✅          | ❌         | `parse_files` |
| JSON             | ✅                            | ❌          | ✅         | `copy_files` |
| COMPRESSED_JSON  | ✅                            | ✅          | ✅         | `parse_files` if flexible logic needed |
| XML              | ✅                            | ❌          | ✅         | `copy_files` |
| Unstructured (PDFs,Images,Documents)     | ❌                            | ❌          | ✅         | `copy_files` |

!!! tip "Unstructured Files"
    It is common pattern to use EL jobs to `copy_files` from various sources into the [unstructured zone](../destination.md#unstructured), then leverage Databricks to process them directly—particularly useful for ML and GenAI workflows.


---

## 📥 Example Configs

### ✅ S3 with `copy_files` for unstructured data

```yaml title="el/s3_unstructured.yml" hl_lines="20"
auto_compile_prod_from_stage_target: True
stage:
  sources:
    filesystem:
      credentials:

      copy_files:
        - table_name: B4U0027804
          bucket_url: "s3://testdltdata/datapath/"
          file_pattern: "B4U0027804.*.csv"
          is_file_incremental: False

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
      destination_layer: unstructured
```

### ✅ S3 with `parse_files`

```yaml title="el/s3_parse.yml"
stage:
  sources:
    filesystem:
      credentials:
        # assume role using env: DLT_PROJECT_AWS_ROLE_ARN

      parse_files:
        - table_name: test_s3
          file_type: csv
          bucket_url: "s3://s3-landingzone-9212-d-001/training/"
          file_pattern: "^test.*[.]csv"
          dlt_project_aws_role_arn: <dlt_project_aws_role_arn>
          dlt_project_aws_external_id: <dlt_project_aws_external_id>

        - table_name: test_compress_json
          file_type: compressed_json
          bucket_url: "s3://s3-landingzone-9212-d-001/training/compress_json/"
          file_pattern: "^.*[.]zip"
          parse_kwargs: {}
          dlt_project_aws_role_arn: <dlt_project_aws_role_arn>
          dlt_project_aws_external_id: <dlt_project_aws_external_id>

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
```

### ✅ Azure Blob Storage with `parse_files` using `if_only_latest_group`

```yaml title="el/adls_parse.yml"
auto_compile_prod_from_stage_target: False
stage:
  sources:
    filesystem:
      credentials:
        azure_storage_account_name: datalabhomedirs 
        azure_storage_sas_token : "{{EL-MFG-STG--TEST-SAS}}"
      parse_files:
        - table_name: test_adls_parse
          file_type: parquet
          bucket_url: "az://labusers/sd41847/el_source_test/"
          file_pattern: "^.*[.]parquet(.*)"
          if_only_latest_group: True
          latest_group_datetime_formatFalse: "%Y%m%d%H%M%S"
          parse_kwargs:
            chunk_size: 1000
        - table_name: test_adls_parse_sav
          is_file_incremental: False
          file_type: sav
          bucket_url: "az://labusers/sd41847/el_framework_test/sav/"
          file_pattern: "^.*[.]sav"
          parse_kwargs: {"metadataonly": False, "chunksize": 100000}

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}" 
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
```

---

### ✅ Azure Blob Storage with `parse_files` for fixed-width `.dat`

Fixed-width `.dat` files (e.g. SAP table dumps) have no header or delimiter, so the column
layout is supplied in `parse_kwargs` and passed straight to `pandas.read_fwf`: give either
`colspecs` (list of `[start, end]` pairs, end-exclusive) or `widths`, plus `names` for the
column names.

```yaml title="el/adls_parse_dat.yml" hl_lines="9 12 13 14"
auto_compile_prod_from_stage_target: False
stage:
  sources:
    filesystem:
      credentials:
        azure_storage_account_name: landingzonestlastage
      parse_files:
        - table_name: test_adls_parse_dat
          file_type: dat
          bucket_url: "az://eelandingzone/el_framework_test/dat/"
          file_pattern: "^.*[.]dat"
          parse_kwargs:
            colspecs: [[0, 18], [20, 28], [28, 43]]
            names: ["ebeln_ebelp", "aedat", "txz01"]
            chunksize: 100000

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: el_test
      business_domain_code: ict
```

---

### ✅ SFTP (MTS2) with `parse_files`

```yaml title="el/mts2_sftp.yml"
auto_compile_prod_from_stage_target: True
stage_to_prod_config_mapping:
  - {"pattern": "mts2.preprod.inetpsa.com", "replacement": "mts2.inetpsa.com"}

stage:
  sources:
    filesystem:
      credentials:
        sftp_username: "MWPDUBGO"
        sftp_password: "{{EL-PUR-STG--SMD-MTS2-MWPDUBGO}}"

      parse_files:
        - table_name: smd_t_sup_supplier
          bucket_url: sftp://mts2.preprod.inetpsa.com/Inbox/
          file_type: csv
          file_pattern: '^smd_t_sup_supplier_\d{14}\.csv'
          parse_kwargs: {"sep": ";", "index_col": False, "dtype": "str"}

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: orion
      business_domain_code: pur
```

#### MTS2 managed technical accounts

To facilitate the access to MTS2, lakehouse team has created a set of technical accounts, to be used for receiving files. They are managed per business domain and per environment. The list is as below:

##### Account Preprod and Prod

| Account Preprod | Account Prod | Description                                      | Domain Name |
|----------------|-------------|------------------------------------------------|----------|
| MWPDUBGG      | MZPDUBEG    | Technical account for DLT on MTS2 by business | AFS      |
| MWPDUBGH      | MZPDUBEH    | Technical account for DLT on MTS2 by business | CEC      |
| MWPDUBGI      | MZPDUBEI    | Technical account for DLT on MTS2 by business | CRM      |
| MWPDUBGJ      | MZPDUBEJ    | Technical account for DLT on MTS2 by business | CXS      |
| MWPDUBGK      | MZPDUBEK    | Technical account for DLT on MTS2 by business | ENG      |
| MWPDUBGL      | MZPDUBEL    | Technical account for DLT on MTS2 by business | FIN      |
| MWPDUBGM      | MZPDUBEM    | Technical account for DLT on MTS2 by business | HRC      |
| MWPDUBGN      | MZPDUBEN    | Technical account for DLT on MTS2 by business | MFG      |
| MWPDUBGO      | MZPDUBEO    | Technical account for DLT on MTS2 by business | PUR      |
| MWPDUBGP      | MZPDUBEP    | Technical account for DLT on MTS2 by business | QLT      |
| MWPDUBGQ      | MZPDUBEQ    | Technical account for DLT on MTS2 by business | SAL      |
| MWPDUBGR      | MZPDUBER    | Technical account for DLT on MTS2 by business | SCM      |
| MWPDUBGS      | MZPDUBES    | Technical account for DLT on MTS2 by business | VHC      |
| MWPDUBGT      | MZPDUBET    | Technical account for DLT on MTS2 by business | VHI      |
| MWPDUBGU      | MZPDUBEU    | Technical account for DLT on MTS2 by business | PLA      |
| MWPDUBGV      | MZPDUBEV    | Technical account for DLT on MTS2 by business | ICT      |

!!! tip "Use managed credentials"
    Use MTS2 technical accounts and follow naming conventions:  
    `EL-<DOMAIN>-<ENV>--<PROJECT>-MTS2-<TECH_ACCOUNT_NAME>`.

---

## 🔗 Additional Resources

| Resource | Link |
|---------|------|
| **GIFT** – File flow governance | [http://gift.inetpsa.com/](http://gift.inetpsa.com/) |
| **Filebox** – Generic SFTP | [https://filebox.stellantis.com/](https://filebox.stellantis.com/) |
| **EMEA HUB Integration** | [Integration Guide (PDF)](https://shiftup.sharepoint.com/sites/GDP_CCOE/Shared%20Documents/Forms/AllItems.aspx?FolderCTID=0x01200057B54905AED527478834A15A5839FACB&id=%2Fsites%2FGDP%5FCCOE%2FShared%20Documents%2FCloud%20Adoption%2FMedia%2FTransfer%20files) |
| **AWS Access** | [Stellantis AWS Portal](https://shiftup.sharepoint.com/sites/GDP_CCOE/SitePages/aaw_Account_Programmatic-access.aspx?web=1) |

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../../elt_introduction.md).
- [EL Introduction](../introduction.md) — how Extract-and-Load works
- [Config YML file explained](../yaml_config_file_explained.md) — how every source is configured
- [Supported sources — Summary](./summary.md) — the full connector list
