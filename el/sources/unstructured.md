# 🧠 Unstructured Source in EL Framework

## 📖 What This Source Does

The `unstructured` source reads documents from a folder or bucket and prepares them for retrieval-augmented generation (RAG), enterprise search, and Q&A assistants.

It provides two separate resources:

- **`parse_documents`** — reads raw files (PDF, DOCX, PPTX, XLSX, HTML, images, etc.), converts them to structured markdown with **Docling** or **Snowflake `AI_PARSE_DOCUMENT`** (selected via `parse_backend`), and stores the markdown output in the destination.
- **`chunk_documents`** — reads markdown files (either from a folder or from `parse_documents` output stored as markdown), splits them into retrieval-ready chunks using **chonkie** or a markdown-aware splitter, enriches each chunk with metadata, and stores the results as **Parquet** files.

This source is intended for:

- ✅ Internal technical documentation
- ✅ Knowledge base content
- ✅ Markdown and HTML documentation trees
- ✅ PDF, DOCX, PPTX, XLSX, and image-based documents
- ✅ RAG, enterprise search, and Q&A assistant preparation

!!! tip "Native Snowflake AI parsing is available"
    `parse_documents` supports **Snowflake `AI_PARSE_DOCUMENT`** as an alternative to Docling via `parse_backend: ai_parse_document`. Extraction runs inside Snowflake: the framework creates a **temporary external stage** over `bucket_url` from a storage integration, parses the files in place, then drops the stage — no separate setup required. The stage is created in (and dropped from) the **project's monitoring schema**, resolved per-target by the framework. See [`parse_backend: ai_parse_document`](#parse_backend-ai_parse_document) below.

---

## 🧬 Downstream Integration Paths

The chunk Parquet files this source produces feed **two downstream integration paths**. The `parse_documents` and `chunk_documents` config is identical for both — they diverge only at the **`destination_layer`** of the chunk task and in what consumes the result.

| Aspect | 🧱 Databricks Path | ❄️ Snowflake Path |
| ------ | ----------------- | ----------------- |
| `destination_layer` | `unstructured` | `landingzone` |
| Storage | Unstructured zone (ADLS / S3), mounted as a Databricks Volume | Landingzone Parquet → Snowflake table |
| Load step | None — consumed directly via Volume mount | `dbt load` (`COPY INTO`) |
| Retrieval | Databricks AI / ML / GenAI workloads | Cortex Search service (exposed via MCP) |
| Use when | Consumers run in Databricks | Consumers run in Snowflake |

This page documents the `unstructured` source itself; the YAML examples below target the **Databricks path** (`destination_layer: unstructured`). For the full Snowflake walkthrough (`dbt load` → Cortex Search), see the [Snowflake Integration Path](../unstructured.md#-snowflake-integration-path).

---

## 🗂️ Resource Names

| `source_type`  | `resource_name`   | Purpose                        |
| -------------- | ----------------- | ------------------------------ |
| `unstructured` | `parse_documents` | Converts raw files to markdown |
| `unstructured` | `chunk_documents` | Chunks markdown files into metadata-enriched Parquet files |

---

## 📤 `chunk_documents` Output Format

Each output row is stored as a **Parquet** file and contains the chunk text together with metadata derived from the source file and its document structure:

| Field | Description |
| ----- | ----------- |
| `text` | The chunk text content. |
| `chunk_index` | Zero-based position of this chunk within the source file. |
| `chunk_description` | Human-readable label assembled from heading context (set by `chunk_description_mode`). |
| `source_file` | Relative path of the source markdown file. |
| `load_id` | Pipeline run identifier. |
| `file_id` | Unique identifier of the source file within the run. |

!!! tip "Metadata and retrieval quality"
    `chunk_description` is particularly useful as a prefix or metadata filter in RAG pipelines. Use `chunk_description_mode: heuristic` (the default) to let the framework infer it from the heading hierarchy automatically.

!!! note "Loading chunks into Snowflake"
    Because each row is a **Parquet** file, the output is directly loadable with `dbt load` (`file_type: PARQUET`) into a Snowflake table that a Cortex Search service can index. Set `destination_layer: landingzone` on the chunk task and follow the [Snowflake Integration Path](../unstructured.md#-snowflake-integration-path).

---

## 📤 Recommended Patterns

### 🔄 Pattern A — Parse then chunk (two pipelines)

This is the recommended production pattern for non-markdown source documents:

```text
Task 1: unstructured/parse_documents  →  unstructured zone (stores .md files)
Task 2: unstructured/chunk_documents  →  unstructured zone (stores chunk files)
```

### 📄 Pattern B — Chunk markdown directly (one pipeline)

Use this when source files are already in markdown format:

```text
Task: unstructured/chunk_documents  →  unstructured zone (stores chunk files)
```

### 🏭 Pattern C — Full three-tasks flow

Use this when raw files come from an external system that needs to be mirrored to the landing zone first:

```text
Task 1: filesystem/copy_files        →  unstructured zone (raw files)
Task 2: unstructured/parse_documents →  unstructured zone (stores .md files)
Task 3: unstructured/chunk_documents →  unstructured zone (stores chunk files)
```

---

## 🗂️ Supported File Types

### 📄 `parse_documents` (input file types)

| Type | Notes |
| ---- | ----- |
| `pdf` | Supports OCR and table structure extraction |
| `docx` | Microsoft Word |
| `pptx` | Microsoft PowerPoint |
| `xlsx` | Microsoft Excel |
| `html` | HTML pages |
| `adoc` | AsciiDoc |
| `png`, `jpg`, `jpeg`, `tiff`, `bmp`, `webp` | Image files — enable `do_ocr: true` |

### ✂️ `chunk_documents` (input file type)

`chunk_documents` always reads `.md` (markdown) files. The `file_pattern` must target `.md` files — a validation error is raised otherwise. No `file_type` field is needed.

---

## 🔬 How Docling Works

[Docling](https://github.com/DS4SD/docling) is the parsing engine behind `parse_documents`. It converts raw files into a structured document model, which the framework then exports to **markdown**.

### 📜 The Markdown Contract

Markdown is the interface between `parse_documents` and `chunk_documents`:

1. Docling parses each source file into a structured document.
2. The framework exports that document to markdown.
3. `chunk_documents` operates on that markdown text — not on the raw file.

This is intentional:

- Markdown provides one consistent intermediate format across PDF, DOCX, PPTX, HTML, and OCR'd images.
- It preserves lightweight structure such as headings, lists, and tables better than plain text.
- The heading hierarchy is used downstream to derive section context labels for each chunk.

### 🗺️ Tuning in Phases

Most teams don't need every Docling option. A practical progression:

| Phase | When | Typical options |
| ----- | ---- | --------------- |
| **Phase 1** — just make it work | First project, markdown/DOCX/simple PDFs | `file_type`, `chunk_by`, `chunk_size`, `chunk_overlap`, `is_file_incremental` |
| **Phase 2** — PDF quality tuning | PDFs with scanned pages, tables, or embedded text | `do_ocr`, `do_table_structure`, `force_backend_text`, `max_num_pages`, `max_file_size` |
| **Phase 3** — advanced tuning | Debugging difficult files, optimizing throughput | `do_code_enrichment`, `do_formula_enrichment`, `ocr_batch_size`, `layout_batch_size`, `document_timeout`, `artifacts_path` |

> If retrieval quality is poor, the root cause is usually **chunking**, not Docling parsing. Adjust `chunk_size` and `chunk_by` before touching advanced Docling controls.

### 🧠 Practical Rules

- **Clean digital PDF** → try `force_backend_text: true` to trust the embedded text layer.
- **Mixed or scanned PDF** → keep `do_ocr: true` and leave `force_backend_text` unset.
- **PDFs with tables** → always set `do_table_structure: true`.
- **Developer docs / runbooks** → add `do_code_enrichment: true`.
- **Scientific or finance docs** → add `do_formula_enrichment: true`.
- **Unknown batch from production** → add `max_num_pages` and `document_timeout` as safety guards.

---

## 🚀 Recommended Starting Points

### 💬 Q&A assistant over internal technical documents

```yaml
stage:
  sources:
    unstructured:
      chunk_documents:
        - table_name: internal_docs_chunks
          bucket_url: "./docs/"
          file_pattern: "^.*[.]md$"
          is_nested_folder: true
          chunk_backend: chonkie
          chunk_by: sentence
          chunk_size: 512
          chunk_overlap: 40
          is_file_incremental: true
```

!!! tip "Filter which nested folders are read"
    The `unstructured` source reuses the filesystem file-selection options. With `is_nested_folder: true` you can add `folder_path_pattern` (since `1.0.0`) — a regex matched against the relative folder path — to restrict the read to specific subfolders. See [Filtering nested folders](filesystem.md#filtering-nested-folders).

### 📑 PDF-first project (parse + chunk)

**Task 1 — parse:**

```yaml
stage:
  sources:
    unstructured:
      parse_documents:
        - table_name: product_docs_parsed
          bucket_url: "./docs/pdf/"
          file_pattern: "^.*[.]pdf$"
          file_type: pdf
          do_ocr: true
          do_table_structure: true
          is_file_incremental: true

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: my_app
      business_domain_code: ict
      schema_contract: add_new_column
```

**Task 2 — chunk:**

```yaml
stage:
  sources:
    unstructured:
      chunk_documents:
        - table_name: product_docs_chunks
          bucket_url: "<path to parse_documents output>/"
          file_pattern: "^.*[.]md$"
          chunk_backend: chonkie
          chunk_by: sentence
          chunk_size: 384
          chunk_overlap: 40
          is_file_incremental: true
```

---

## 🏗️ Three-Tasks Architecture (Production)

The recommended production pattern for files from external systems splits ingestion into three separate EL pipelines. The **first two tasks are identical for both integration paths** — only the chunk task's `destination_layer` differs (see [Downstream Integration Paths](#-downstream-integration-paths)).

### 🧱 Databricks path — chunk to the `unstructured` zone

Set `destination_layer: unstructured` on the chunk task. All outputs land in the same zone, mounted as a Databricks Volume.

```mermaid
flowchart LR
    ext["External System<br/>(S3, Azure, SFTP, ...)"]

    subgraph zone["Unstructured Zone — Azure ADLS / AWS S3"]
        t1["Task 1<br/>filesystem/copy_files<br/><i>raw/</i>"]
        t2["Task 2<br/>unstructured/parse_documents<br/><i>parsed/</i>"]
        t3["Task 3<br/>unstructured/chunk_documents<br/><i>chunks/</i>"]
    end

    db["Databricks<br/>Volume Mount<br/>AI/ML Workloads"]

    ext --> t1 --> t2 --> t3 --> db
```

**Why three tasks?**

- All outputs land in the **same unstructured zone**, organized by sub-folder.
- The entire zone is mounted as a **Databricks Volume** — raw files, markdown, and chunks are all accessible.
- Multiple teams can contribute files using different copy jobs.
- Parsing and chunking are decoupled — each can be scheduled, retried, and monitored independently.

### ❄️ Snowflake path — chunk to the `landingzone`

Keep Tasks 1–2 as-is, but set `destination_layer: landingzone` on the chunk task so `dbt load` can ingest the Parquet chunks into a Standard Layer table for Cortex Search.

```mermaid
flowchart LR
    ext["External System<br/>(S3, Azure, SFTP, ...)"]

    subgraph zone["Unstructured Zone"]
        t1["Task 1<br/>filesystem/copy_files<br/><i>raw/</i>"]
        t2["Task 2<br/>unstructured/parse_documents<br/><i>parsed/</i>"]
    end

    t3["Task 3<br/>unstructured/chunk_documents<br/><b>destination_layer: landingzone</b>"]
    lz[("Landingzone<br/>Parquet chunks")]

    subgraph snow["Snowflake"]
        st["dbt load → Standard Layer table"]
        cs["Cortex Search service"]
    end

    ext --> t1 --> t2 --> t3 --> lz --> st --> cs
```

See the [Snowflake Integration Path](../unstructured.md#-snowflake-integration-path) for the full `dbt load` and Cortex Search walkthrough.

---

### 📥 Task 1 — Copy files into the unstructured landing zone

Use the `filesystem` source with `copy_files` and set `destination_layer: unstructured`.

```yaml
stage:
  sources:
    filesystem:
      credentials:
        azure_storage_account_name: <storage_account>
        azure_storage_client_id: "{{EL-<DOMAIN>-STG--<PROJECT>-ADLS-CLIENT-ID}}"
        azure_storage_client_secret: "{{EL-<DOMAIN>-STG--<PROJECT>-ADLS-CLIENT-SECRET}}"
        azure_storage_tenant_id: "{{EL-<DOMAIN>-STG--<PROJECT>-ADLS-PRINCIPAL-ID}}"

      copy_files:
        - table_name: my_documents
          bucket_url: "az://source-container/incoming-docs/"
          file_pattern: "^.*[.]pdf$"
          is_nested_folder: true
          is_file_incremental: true

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: my_app
      business_domain_code: ict
      destination_layer: unstructured
```

The files will land at:

- **Azure:** `az://<domain_code>/data/unstructured/<region_code>/<application_data_source_code>/my_documents/`
- **AWS:** `s3://<datalake_bucket>/unstructured/<application_data_source_code>/my_documents/`

See [Filesystem source](filesystem.md) and [Destination](../destination.md#unstructured) for full details.

---

### 🔬 Task 2 — Parse files into markdown

Point `bucket_url` at the landing zone folder from Pipeline 1.

```yaml
stage:
  sources:
    unstructured:
      parse_documents:
        - table_name: my_documents_parsed
          bucket_url: "az://<domain_code>/data/unstructured/ee/my_app/my_documents/"
          file_pattern: "^.*[.]pdf$"
          file_type: pdf
          is_nested_folder: true
          is_file_incremental: true
          do_ocr: true
          do_table_structure: true

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: my_app
      business_domain_code: ict
      schema_contract: add_new_column
```

---

### ✂️ Task 3 — Chunk markdown into rows

Point `bucket_url` at the markdown output folder from Pipeline 2.

```yaml
stage:
  sources:
    unstructured:
      chunk_documents:
        - table_name: my_documents_chunks
          bucket_url: "<path to parse_documents output>/"
          file_pattern: "^.*[.]md$"
          is_nested_folder: true
          is_file_incremental: true
          chunk_backend: chonkie
          chunk_by: sentence
          chunk_size: 384
          chunk_overlap: 40

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: my_app
      business_domain_code: ict
      schema_contract: add_new_column
```

> 📌 `is_file_incremental: true` in Pipeline 3 means only newly arrived files are re-chunked. This keeps the job fast even as the markdown store grows.

---

## ⚙️ Main Parameters

### 📁 File selection (both resources)

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `table_name` | string | required | Output table name. Use one table per retrieval use case. |
| `bucket_url` | string | required | Folder or bucket path containing input files. Must end with `/`. |
| `file_pattern` | string | required | Regex to select files. Must start with `^`. Example: `^.*[.]pdf$` |
| `folder_path_pattern` | string | `null` | Regex applied to the relative folder path (not file name). Requires `is_nested_folder: true`. Useful for excluding sub-trees. |
| `is_nested_folder` | bool | `false` | Recursively traverse nested folders. |
| `is_file_incremental` | bool | `false` | Only process newly modified files. |
| `files_per_page` | int | `100` | Number of files processed per pipeline page. |
| `limit` | int | `null` | Optional hard cap on files to process. |
| `is_file_mandatory` | bool | `false` | Raise an error if no files match. |
| `if_skip_empty_file` | bool | `true` | Skip empty files silently. |

### 🔬 `parse_documents` specific

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `file_type` | string | required | Input document format. See supported types above. |
| `parse_backend` | string | `docling` | Parsing backend: `docling` (in-Python) or `ai_parse_document` (Snowflake `AI_PARSE_DOCUMENT`). See [below](#parse_backend-ai_parse_document). |

#### `parse_backend: ai_parse_document`

Runs extraction inside Snowflake via the Cortex `AI_PARSE_DOCUMENT` function instead of the in-Python Docling pipeline. It produces the same one-row-per-document markdown output, so chunking and downstream indexing are unchanged. The framework creates a **temporary external stage** over `bucket_url`, parses each file in place, then drops the stage. The stage lives in the **project's monitoring schema** (`DB_MONITORING<suffix>.<domain>_<project>__EL_MONITORING`), resolved per-target by the framework — there is no stage schema to configure.

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `storage_integration` | string | per-target default | Snowflake storage integration used to create the temporary external stage over `bucket_url`. Defaults to the per-target landing-zone integration (`LZ_LAB` / `LZ_STAGE` / `LZ_PROD`); set only to override. |
| `ai_parse_mode` | string | `LAYOUT` | `LAYOUT` returns layout-aware markdown (tables preserved — recommended for RAG); `OCR` returns plain text only (the row's `content_format` becomes `text`). |
| `snowflake_role` | string | `null` | Optional Snowflake role override for the connection that runs `AI_PARSE_DOCUMENT`. |

**Supported file types:** `pdf`, `docx`, `pptx`, `png`, `jpg`, `jpeg`, `tiff`, `html` (subset of the Docling-supported list).

**Prerequisites:**

- The parse task must have the `SNOWFLAKE_*` connection env vars set, even when the destination is filesystem, because extraction runs as a Snowflake query.
- The role running the parse needs `CREATE STAGE` on the project's monitoring schema (where the temporary stage is created and dropped). This schema must already exist.
- `DBT_RAW_LAYER_ACCOUNT_URL` holds the storage-account base URL the stage is rooted at (e.g. `azure://myacct.blob.core.windows.net/`). The framework config sets this per-target from `adls_lz_account_url`; export it explicitly only to override.

```yaml
parse_documents:
  - table_name: policies_ai_parse
    bucket_url: "az://my-container/docs/"
    file_pattern: "^.*[.]pdf$"
    is_nested_folder: true
    file_type: pdf
    parse_backend: ai_parse_document
    ai_parse_mode: LAYOUT
    # storage_integration defaults to LZ_<target>; set it only to override:
    # storage_integration: MY_STORAGE_INTEGRATION
```

### ✂️ `chunk_documents` specific

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `chunk_backend` | string | `chonkie` | Chunking engine: `chonkie` or `markdown`. See section below. |
| `chunk_by` | string | `token` | Chunking strategy: `token`, `sentence`, `semantic`, or `none`. |
| `chunk_size` | int | required | Maximum target size for each chunk. |
| `chunk_overlap` | int | required | Overlap between neighboring chunks. |
| `tokenizer` | string | `approx` | Tokenizer for chunk size measurement. `approx` uses 1 token ≈ 4 characters. See tokenizer section below. |
| `markdown_split_heading_level` | int | `null` | For `chunk_backend: markdown`: heading level used for section splitting (1–6). |
| `chunk_description_mode` | string | `heuristic` | Controls generation of a human-readable chunk label. `heuristic` assembles a label from heading context; `none` skips it. |
| `regex_replacements` | list | `null` | List of regex substitutions applied to markdown text before chunking. Each entry needs `pattern`, `replacement` (default: `""`), and optional `flags` (`ignorecase`, `multiline`, `dotall`). |

---

## 🧩 Chunking Backend Guide

### `chunk_backend: chonkie` (default)

Uses the [chonkie](https://github.com/bhavnicksm/chonkie) library. Supports `token`, `sentence`, and `semantic` strategies. Best for prose-heavy documents where natural language boundaries matter.

### `chunk_backend: markdown`

A markdown-aware splitter that respects heading structure, table boundaries, and code blocks before falling back to text splitting. Does not use chonkie.

Use `markdown_split_heading_level` to control which heading level triggers a section split.

When `chunk_backend: markdown` and `chunk_by: semantic`: heading-based section splitting runs first, then semantic chunking runs inside each section. Semantic chunks will not cross section boundaries.

---

## ✂️ Chunking Strategy Guide

### 🔢 When to use `token`

- You want predictable chunk size.
- You work with long technical documents.
- You care more about consistency than natural language boundaries.

Typical `chunk_size` values: `512` to `2048`.

### 💬 When to use `sentence`

- You are building a chatbot or Q&A assistant.
- You want chunks to read more naturally.
- Your documents are mostly prose.

Typical `chunk_size` values: `256` to `512`.

### 🧠 When to use `semantic`

- Basic chunking is not enough.
- You can afford slower processing.
- You want chunks grouped by meaning rather than length.

### 📦 When to use `none`

- You want the full document content as a single chunk row.
- Use with `chunk_backend: chonkie` only.

### 📊 Chunk size guidance by use case

| Use case | Recommended `chunk_size` | Recommended `chunk_overlap` |
| -------- | ------------------------ | --------------------------- |
| Q&A assistant | `256` to `512` | `32` to `64` |
| Enterprise search | `384` to `768` | `40` to `64` |
| Compliance and legal | `1024` to `2048` | `64` to `128` |
| Summarization | `2048` and above | `0` to `64` |

---

## 🔤 Tokenizer Options

| Value | Description |
| ----- | ----------- |
| `approx` | 1 token ≈ 4 characters (LLM rule of thumb, **default**) |
| `character` | Raw character count |
| `word` | Whitespace word count |
| `Snowflake/snowflake-arctic-embed-m` | Exact subword count matching Cortex Search tokenization |
| `Snowflake/snowflake-arctic-embed-l` | Same, larger model variant |
| `sentence-transformers/all-MiniLM-L6-v2` | HuggingFace sentence transformer |
| `bert-base-uncased` | BERT tokenizer |
| Any HuggingFace model name | Uses `AutoTokenizer` for exact subword counts |

---

## 🔬 Docling Parsing Options

These apply to `parse_documents` only. See [How Docling Works](#-how-docling-works) for guidance on which phase each option belongs to.

### 🔧 Common convert controls

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `raises_on_error` | bool | `null` | If `true`, raises on parsing failure immediately. Keep `false` for batch ingestion unless debugging. |
| `max_num_pages` | int | `null` | Hard limit on pages Docling will parse. Use `5`–`20` for local tests; `200`–`500` as a production safety guard against oversized files. |
| `max_file_size` | int | `null` | Hard limit on file size in bytes. Good protection against unexpectedly large documents in a batch. |

### 📑 PDF and image controls

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `do_ocr` | bool | `null` | Enables OCR for scanned or image-based PDFs. Keep `true` when documents may be scanned — disabling it on scanned PDFs causes silent quality loss. |
| `do_table_structure` | bool | `null` | Preserves table structure during parsing. Recommended for reports, invoices, and technical documents. |
| `force_backend_text` | bool | `null` | Forces use of the PDF's embedded text layer instead of layout-based extraction. Use for clean digital PDFs only — avoid for scanned or mixed PDFs. |
| `do_code_enrichment` | bool | `null` | Improves handling of code blocks in the parsed output. Useful for developer docs, runbooks, and API manuals. |
| `do_formula_enrichment` | bool | `null` | Improves formula and equation recognition. Useful for scientific, engineering, or finance documents. |
| `images_scale` | float | `null` | Page rendering resolution for OCR and layout detection. `1.0` is the default. `1.5`–`2.0` improves quality for harder scanned documents at higher compute cost. |
| `generate_page_images` | bool | `null` | Keeps rendered page images in the output. Usually only needed for debugging or downstream image workflows. |
| `generate_picture_images` | bool | `null` | Extracts individual embedded images from the document. Useful when pictures need to be stored or analyzed separately. |
| `generate_parsed_pages` | bool | `null` | Keeps extra per-page parsing artifacts. Mainly useful for debugging difficult files. |

### ⚡ Throughput and runtime controls

These are Phase 3 options — only tune them after establishing a baseline.

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `document_timeout` | float | `null` | Max processing time per document in seconds. A good safety guard in production to prevent one slow file from stalling the pipeline. |
| `ocr_batch_size` | int | `null` | OCR batch size inside the PDF pipeline. Larger values improve throughput but increase memory pressure. |
| `layout_batch_size` | int | `null` | Layout detection batch size. Same trade-off as `ocr_batch_size`. |
| `table_batch_size` | int | `null` | Table detection batch size. Same trade-off as `ocr_batch_size`. |
| `batch_polling_interval_seconds` | float | `null` | Controls how quickly threaded pipeline stages gather work. Advanced tuning only. |
| `queue_max_size` | int | `null` | Limits the internal queue between pipeline stages. Useful when memory needs tighter control. |

### 🌐 HTML and Markdown controls

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `html_fetch_images` | bool | `null` | Allows the HTML backend to fetch external image resources. Leave `false` unless image content is needed. |
| `html_add_title` | bool | `null` | Adds the HTML page title into the parsed document. Usually beneficial. |
| `html_infer_furniture` | bool | `null` | Identifies content before the first heading as page furniture (navigation, banners). Usually beneficial for web pages. |

### 🔐 Security and deployment controls

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `pdf_password` | string | `null` | Password for protected PDFs. Use only when source documents are encrypted. |
| `enable_remote_services` | bool | `null` | Allows pipeline features that call remote services. Keep disabled unless a specific feature requires it. |
| `allow_external_plugins` | bool | `null` | Allows external Docling plugins. Keep disabled unless explicitly required. |
| `artifacts_path` | string | `null` | Path to pre-downloaded Docling model artifacts. Useful for offline execution and air-gapped environments. |

---

## 🛠️ Advanced Chunking Parameters

These apply mainly to `sentence` and `semantic` chunking with `chunk_backend: chonkie`.

| Field | Applies to | Description |
| ----- | ---------- | ----------- |
| `min_sentences_per_chunk` | sentence, semantic | Prevents very small chunks. |
| `min_characters_per_sentence` | sentence, semantic | Filters out very short sentence fragments. |
| `delim` | sentence, semantic | Custom delimiters for sentence-like splitting. |
| `include_delim` | sentence, semantic | Whether to include the delimiter in the `prev` or `next` chunk. |
| `approximate` | sentence | Speed and approximation control for sentence chunking. |
| `embedding_model` | semantic | Embedding model for semantic similarity. |
| `threshold` | semantic | Similarity threshold for grouping sentences into a chunk. |
| `similarity_window` | semantic | Window of sentences compared for similarity. |
| `skip_window` | semantic | Number of sentences to skip during comparison. |
| `filter_window` | semantic | Window size for smoothing similarity scores. |
| `filter_polyorder` | semantic | Polynomial order for the smoothing filter. |
| `filter_tolerance` | semantic | Tolerance for boundary detection after smoothing. |

---

## 🎯 Recommended Presets

### 💬 Internal Q&A bot

```yaml
chunk_backend: chonkie
chunk_by: sentence
chunk_size: 384
chunk_overlap: 40
do_ocr: true
do_table_structure: true
```

### ⚖️ Compliance or audit search

```yaml
chunk_backend: chonkie
chunk_by: token
chunk_size: 1024
chunk_overlap: 128
do_ocr: true
do_table_structure: true
```

### 📄 Clean digital PDFs only

```yaml
chunk_backend: chonkie
chunk_by: sentence
chunk_size: 384
chunk_overlap: 40
do_ocr: false
force_backend_text: true
```

### 💻 Developer documentation (markdown-aware)

```yaml
chunk_backend: markdown
chunk_size: 512
chunk_overlap: 50
tokenizer: Snowflake/snowflake-arctic-embed-m
markdown_split_heading_level: 3
do_code_enrichment: true
```

---

## 📋 Example Configs

### 📁 Local technical documentation tree (direct markdown chunking)

```yaml
stage:
  sources:
    unstructured:
      chunk_documents:
        - table_name: unstructured_docs_local
          bucket_url: "../doc00/docs/development_guidelines/"
          file_pattern: "^.*[.]md$"
          is_nested_folder: true
          folder_path_pattern: "^(?!.*databricks).*$"
          chunk_backend: markdown
          chunk_size: 512
          chunk_overlap: 50
          tokenizer: Snowflake/snowflake-arctic-embed-m
          markdown_split_heading_level: 3
          chunk_description_mode: heuristic

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: ci
      business_domain_code: ict
      schema_contract: add_new_column
```

### 📑 PDF parsing pipeline

```yaml
stage:
  sources:
    unstructured:
      parse_documents:
        - table_name: pdf_docs_parsed
          bucket_url: "./docs/"
          file_pattern: "^.*[.]pdf$"
          file_type: pdf
          is_file_incremental: true
          do_ocr: true
          do_table_structure: true

  destination:
    filesystem:
      layout: "{table_name}/{table_name}_{load_id}_{file_id}.{ext}"
      bucket_url: "{{DLT_BUCKET_URL}}"
      region_code: ee
      application_data_source_code: my_app
      business_domain_code: ict
      schema_contract: add_new_column
```

### ✂️ PDF chunk pipeline (after parse)

```yaml
stage:
  sources:
    unstructured:
      chunk_documents:
        - table_name: pdf_docs_chunks
          bucket_url: "<path to parse output>/"
          file_pattern: "^.*[.]md$"
          chunk_backend: chonkie
          chunk_by: sentence
          chunk_size: 384
          chunk_overlap: 40
          is_file_incremental: true
```

### 🌐 HTML knowledge base

```yaml
stage:
  sources:
    unstructured:
      parse_documents:
        - table_name: kb_html_parsed
          bucket_url: "./html_docs/"
          file_pattern: "^.*[.]html$"
          file_type: html
          html_add_title: true
          html_infer_furniture: true
```

---

## ⚠️ Common Mistakes

1. Setting `chunk_by` on `chunk_backend: markdown` — `chunk_by` is ignored by the markdown backend (except when `chunk_by: semantic`, which runs as a post-step).
2. Setting `chunk_size` too large for a chatbot. This usually hurts retrieval precision.
3. Disabling OCR on PDFs that contain scanned pages. This causes silent quality loss.
4. Using the same chunking setup for every use case. Search, Q&A, and summarization often need different chunk sizes.
5. Forgetting `is_file_incremental: true` in production-style ingestion.
6. Setting `chunk_overlap >= chunk_size`. This raises a validation error for `token` and `sentence` chunking.
7. Setting `file_type: md` on `parse_documents` — `md` is not a valid parse file type. Use `chunk_documents` to chunk markdown files directly.
8. Leaving `destination.business_domain_code` unset or misaligned with `dags.yml`. For unstructured sources the config check **fails** unless the el config's `destination.business_domain_code` is present and matches the project business domain code declared in `dags.yml`. The `dags.yml` `business_domain_code` is optional and falls back to `domain_name` when unset, so if `dags.yml` has `domain_name: ict` and no `business_domain_code`, the el config must use `business_domain_code: ict`.

---

## 🚧 Current Limitations

- `file_pattern` does not support path-aware filtering over nested relative paths. Use `folder_path_pattern` for folder-level filtering instead.
- The source is designed for document-to-chunk ingestion, not raw file copying. Use `filesystem/copy_files` for raw file mirroring.

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../../elt_introduction.md).
- [EL Introduction](../introduction.md) — how Extract-and-Load works
- [Config YML file explained](../yaml_config_file_explained.md) — how every source is configured
- [Supported sources — Summary](./summary.md) — the full connector list
