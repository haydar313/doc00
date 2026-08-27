
# 🧰 `el_fmk` CLI Documentation

## 📘 Overview
The `el_fmk` command-line interface (CLI) provides tools to:

- Execute **Extract & Load (EL)** tasks  
- Run **CI/CD** operations for EL projects  
- Support **local development** and testing  

---

## 🚀 Installation

Ensure that `el_fmk` is installed and accessible in your Python environment.

🔗 For installation steps, see: [Install el_fmk Package](get_started_in_local_mode.md#install-el-fmk-package)

---

## 🛠️ Usage

```sh
el_fmk [OPTIONS] COMMAND [ARGS]
```

### 🌐 Global Options

| Option       | Description                          |
|--------------|--------------------------------------|
| `--version`  | Print the currently installed version of `el_fmk`. |

---

## 📦 Available Commands

### 1️⃣ `prj_cicd`

Run **CI/CD project tasks** – typically used in CI pipelines.

#### 🔧 Options:
- `--project-folder <str>` (required): Path to the project directory.
- `--task-type <str>` (required): Type of CI/CD task (`deploy`, `build`, etc.).
- `--target <str>` (required): Target environment (`stage`, `prod`, etc.).

#### ✅ Example:
```sh
el_fmk prj_cicd --project-folder my_project --task-type deploy --target stage
```

---

### 2️⃣ `run`

Run an EL task via configuration (used in **Airflow tasks** or programmatically).

#### 🔧 Options:
- `--config <dict>` (required): Python-style dictionary defining the run config.

#### ✅ Example:
```sh
el_fmk run --config "{'project_name': 'my_project', 'target': 'stage', 'domain_name': 'ict'}"
```

---

### 3️⃣ `check`

Validate the EL configurations under the `el/` folder — useful for **pre-commit checks** or CI.

#### 🔧 Options:
- `--project-dir <str>` (default: `.`): Path to the root of your project.
- `--target <str>` (default: `stage`): Target environment.

#### ✅ Example:
```sh
el_fmk check --target stage
```

---

### 4️⃣ `local`

Run EL pipelines **locally** for testing and development.

#### 🔧 Options:

| Option | Description |
|--------|-------------|
| `config_yml_name <str>` | **Required**: Name of the configuration YAML file (with or without `.yml`) |
| `--target <str>` | Target environment (`dev`, `stage`, etc.) |
| `--test-connection <bool>` | Test the source connection (default: `False`) |
| `--limit <int>` | Limit number of extracted records (default: `1`) |
| `--generated-sl-models <bool>` | Generate DBT Standard Layer models (default: `False`) |
| `--loader-file-format <csv|parquet|jsonl>` | Format of the output file (default: `parquet`) |
| `--dev-mode <bool>` | Enable development mode (default: `True`) |
| `--platform <str>` | Target platform; defaults to value in `dags.yml` |
| `--dags-yml-path <str>` | Path to a custom `dags.yml` file |
| `--project-dir <str>` | Project root path (default: `.`) |

#### ✅ Example:
```sh
el_fmk local my_config_file --target stage --limit 1
```

---

## 📁 Environment Handling

- `.env` file is automatically loaded if present.
- When executed in an Airflow environment, logging is automatically configured.

---

## ⚠️ Notes & Troubleshooting

- Ensure dictionary-style arguments (e.g., `--config`) use **valid Python syntax**.
- EL Framework automatically injects secret environment variables (e.g., Snowflake credentials).
- Invalid commands or arguments will raise CLI errors with helpful suggestions.
- Check logs for warnings or validation errors related to configuration files.

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../elt_introduction.md).
- [EL Introduction](./introduction.md) — how Extract-and-Load works
- [Get started in local mode](./get_started_in_local_mode.md) — set up and run locally
- [Deploy EL tasks to Airflow](./airflow_mode.md) — run EL on a schedule
