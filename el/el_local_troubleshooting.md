
# 🛠️ Troubleshooting Local EL Execution

Most users develop on Windows laptops or within PSALib environments, which can cause issues when running the EL Framework in local mode. This guide helps ensure a smoother local development experience.

---

## 🐘 Oracle DB ≤ 11.2

Older Oracle DB versions require a compatible driver: **`cx_Oracle`**

📘 **Reference**: [Installing cx_Oracle on Windows (official)](https://cx-oracle.readthedocs.io/en/latest/user_guide/installation.html#installing-cx-oracle-on-windows)

### ✅ Steps

1. **Install the `cx_Oracle` Python package** in your virtual environment:

   - 🔐 If you're on the Stellantis network (no proxy needed):
     ```batch
     pip install -i http://repository.inetpsa.com/api/pypi/pypi-virtual/simple --trusted-host repository.inetpsa.com --timeout=180 cx_Oracle -U
     ```

   - 🌍 If you're connected to the internet directly:
     ```batch
     pip install cx_Oracle -U
     ```

2. **Download the Oracle Client (Instant Client Libraries)**:
   - Visit the [Oracle Instant Client Download Page](https://www.oracle.com/database/technologies/instant-client/winx64-64-downloads.html).
   - Choose the **Basic Package** for your architecture (typically 64-bit).

3. **Extract** the archive to a directory of your choice.

4. **Update your `local_run.py`** to initialize the Oracle client:
   ```python
   import cx_Oracle
   lib_dir = r"C:\your\path\to\instantclient_<version>"
   cx_Oracle.init_oracle_client(lib_dir=lib_dir)
   ```

5. **Update your source config YAML** to use the correct driver:
   ```yaml
   drivername: "oracle+cx_oracle"
   ```

---

## 🧬 IBM DB2

### ✅ Steps

1. **Download** the **IBM Data Server Driver** (`DSDRIVER.zip`).

2. **Extract** the archive to a local folder.

3. **Run** `setup.exe` from the extracted folder to complete the installation.

4. **Update your `local_run.py`** to include the DLL path:
   ```python
   os.add_dll_directory(r"C:\your\path\to\IBM\IBM DATA SERVER DRIVER\bin")
   ```

---

## ⚙️ Troubleshooting DLT Backends

If you're encountering issues with specific database types or data types in DLT, consult the official DLT documentation:

👉 [DLT Backend Troubleshooting Guide](https://dlthub.com/docs/dlt-ecosystem/verified-sources/sql_database/troubleshooting#troubleshooting-backends)

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../elt_introduction.md).
- [EL Introduction](./introduction.md) — how Extract-and-Load works
- [Get started in local mode](./get_started_in_local_mode.md) — the local run walkthrough
- [el_fmk CLI](./el_fmk_cli.md) — CLI commands for local runs
