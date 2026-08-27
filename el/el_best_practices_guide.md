
## ⚙️ Extract & Load Guide *(Framework Developers Only)*

This guide outlines **best practices** for building reliable, scalable Extract & Load (EL) pipelines. It’s designed to be **technology-agnostic** and free from any specific STLA context.

---

### 📥 Data Extraction

- **Prefer Incremental Loads**  
  Build pipelines incrementally wherever possible to reduce load times and improve efficiency.

- **Use Generators, Not Buffers**  
  Avoid loading all data into memory. Stream data using generators, and offload to disk as needed to stay scalable.

- **Enable Easy Local Testing**  
  Design extractors to run locally without heavy dependencies, allowing quick iteration and debugging.

- **Handle Source-Side Errors**  
  Don’t assume your source will fail loudly. Handle silent failures or subtle inconsistencies gracefully.

- **Use Chunking or Checkpoints**  
  Break large extraction jobs into chunks or use checkpoints to guard against crashes due to unstable networks or timeouts.

- **Retry Logic with Backoff**  
  Implement retries for transient issues (e.g., flaky networks, server hiccups) with exponential backoff to avoid overloading the source.

- **Enforce Data Contracts**  
  Validate inputs if you're ingesting from unreliable sources (e.g., web tracking events) to prevent ingesting garbage data.

---

### 🛠️ Data Normalization

- **Self-Deploying DDLs**  
  Your pipeline should infer or ship its own DDLs (schema definitions). This avoids desynchronization between pipeline logic and database state.

- **Track and Communicate Schema Changes**  
  Monitor schema evolution and notify both data **producers** and **consumers**. Producers can react to accidents, and consumers can curate downstream changes.

- **Type Early, Type Often**  
  Apply typing as early as possible. Relying on "schema-on-read" leads to assumptions that are fragile and error-prone.

- **Automate Typing Where Appropriate**  
  Use tools or logic to infer types automatically. Avoid hardcoding or guessing schemas manually unless necessary.

- **Add DB Performance Hints**  
  Integrate indexing, clustering, or partitioning hints as early as the normalization stage to ensure optimal downstream performance.

---

### 📤 Data Loading & Storage

- **Use Declarative Loaders**  
  Reuse a common, declarative loader function across pipelines. This improves maintainability and enforces good loading practices.

- **Externalize Incremental State**  
  Store your "last loaded value" or other state in a dedicated tracking table, not in the main dataset. This avoids costly full-table scans.

- **Retry Failed Uploads**  
  Implement retry mechanisms for loading failures. Never discard extracted data prematurely — preserve the load package to support retries.

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../elt_introduction.md).
- [EL Introduction](./introduction.md) — how Extract-and-Load works
- [Get started in local mode](./get_started_in_local_mode.md) — apply these practices locally
- [Config YML file explained](./yaml_config_file_explained.md) — config that enforces them
