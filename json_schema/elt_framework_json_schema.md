---
search:
  exclude: true
---

# 📋 ELT Framework JSON Schema Validation

## 🎯 Overview

The ELT Framework provides JSON Schema files that enable **intelligent YAML editing** in VS Code. These schemas are automatically included in **snowflake-dbt-template** repositories, and provide real-time validation, autocomplete, and inline documentation for all configuration files.

!!! success "Included in Templates"
    These JSON schema files are pre-configured in:
    
    - **`snowflake-dbt-template`**: Located under `.github/json_schema/`
    
    When you initialize a new project from either template, schema validation is **automatically enabled** with pre-configured `.vscode/settings.json`.

---

## 📦 Available Schemas

| Schema File | Purpose | Validates |
|------------|---------|-----------|
| **`el_config_schema.json`** | EL Configuration | Extract-Load pipeline configs in `/el/` |
| **`dags_schema.json`** | Airflow DAGs | Airflow DAG configuration in `/airflow/dags.yml` |
| **`dbt_project.json`** | DBT Project | DBT project configuration in `/dbt/dbt_project.yml` |
| **`dbt_yml_files.json`** | DBT Models | DBT model/source/test YAML files in `/dbt/` |

---

## 🚀 Quick Start Guide

### Step 1: Install YAML Extension

!!! tip "Required Extension"
    Install the **YAML extension by Red Hat** in VS Code to enable schema validation.
    
    **Installation Methods**:
    
    === "VS Code Extensions View"
        1. Open VS Code → Extensions (`Ctrl+Shift+X`)
        2. Search for **"YAML"** by Red Hat
        3. Click **Install**
    
    === "Command Line"
        ```bash
        code --install-extension redhat.vscode-yaml
        ```
    
    **Extension ID**: `redhat.vscode-yaml`

### Step 2: Verify Schema Configuration

`snowflake-dbt-template` include a pre-configured `.vscode/settings.json` file that automatically associates schemas with your YAML files.

!!! info "Automatic Configuration"
    If you init project from template repository, schema validation is **already configured**. The `.vscode/settings.json` file contains:
    
    ```json
    {
      "yaml.schemas": {
        ".github/json_schema/el_config_schema.json": ["el/*.yml", "el/**/*.yml"],
        ".github/json_schema/dags_schema.json": ["airflow/dags.yml", "airflow/dags/**/*.yml"],
        ".github/json_schema/dbt_project.json": "dbt/dbt_project.yml",
        ".github/json_schema/dbt_yml_files.json": [
          "dbt/models/**/*.yml",
          "dbt/tests/**/*.yml",
          "dbt/snapshots/**/*.yml",
          "dbt/seeds/**/*.yml"
        ]
      }
    }
    ```

### Step 3: Test Schema Validation

!!! example "Verify It's Working"
    1. Open any YAML file in your project (e.g., `el/my_config.yml`, `airflow/dags.yml`, `dbt/dbt_project.yml`)
    2. Start typing a property name
    3. You should see **autocomplete suggestions** appear
    4. Hover over properties to see **inline documentation**
    5. Intentionally misspell a property → see **red squiggly underlines**

Check out [this video](../dbt/elt_framework_training.md#json-schema-validation) for a walkthrough of setting up and using JSON schema validation in VS Code.

---

## 📚 How to Use Schema Validation

### 🔍 Autocomplete Suggestions

As you type configuration properties, the YAML extension provides intelligent autocomplete based on the schema:

- **Property names**: Type partial text to see available fields
- **Enum values**: Get a dropdown list of valid options
- **Required fields**: Highlighted when missing
- **Data types**: Automatically suggest correct format (string, integer, boolean, etc.)

!!! tip "Trigger Autocomplete Manually"
    Press `Ctrl+Space` (Windows/Linux) or `Cmd+Space` (Mac) to trigger autocomplete at any time.

### 📖 Inline Documentation

Hover your cursor over any property to see:

- **Description**: What the property does
- **Type**: Expected data type
- **Default value**: If applicable
- **Constraints**: Required, enum values, min/max, patterns
- **Examples**: Usage examples for complex properties

### ⚠️ Real-Time Validation

The schema validates your YAML files as you type:

- **Red squiggly underlines**: Invalid values or properties
- **Yellow warnings**: Deprecated or optional recommendations
- **Error messages**: Hover over errors to see details
- **Problems panel**: View all validation issues (`Ctrl+Shift+M`)

### 🔄 Schema Refresh

If schemas are updated in the template:

1. Pull the latest changes from the template repository
2. Reload VS Code window: `Ctrl+Shift+P` → "Developer: Reload Window"
3. Or reload schema cache: `Ctrl+Shift+P` → "YAML: Reload Schema Cache"

---

## 🔧 Advanced Configuration

### Manual Schema Association

If you need to customize schema associations or add new file patterns:

1. Open `.vscode/settings.json` in your project root
2. Modify the `yaml.schemas` object
3. Add or update file glob patterns

!!! example "Custom Pattern Example"
    ```json
    {
      "yaml.schemas": {
        ".github/json_schema/el_config_schema.json": [
          "el/*.yml",
          "el/**/*.yml",
          "custom/el_configs/*.yaml"  // Add custom path
        ]
      }
    }
    ```

### Workspace vs User Settings

- **Workspace settings** (`.vscode/settings.json`): Apply to current project only (recommended)
- **User settings**: Apply globally to all VS Code projects

!!! warning "Use Workspace Settings"
    Always use workspace settings to ensure consistency across team members. The template includes `.vscode/settings.json` in version control.

### Schema Validation Strictness

You can control validation behavior:

```json
{
  "yaml.validate": true,           // Enable validation
  "yaml.hover": true,               // Enable hover documentation
  "yaml.completion": true,          // Enable autocomplete
  "yaml.format.enable": true,       // Enable formatting
  "yaml.schemaStore.enable": false  // Disable public schema store (use only local schemas)
}
```

---

## 🛠️ Troubleshooting

!!! warning "Common Issues & Solutions"
    
    ### Schemas Not Working
    
    **Issue**: No autocomplete or validation appears when editing YAML files
    
    **Solutions**:
    
    1. ✅ Verify YAML extension is installed: Extensions → Search "YAML" → Check for Red Hat's YAML extension
    2. ✅ Check `.vscode/settings.json` exists and contains `yaml.schemas` configuration
    3. ✅ Verify schema file paths match your repository structure
    4. ✅ Ensure schema files exist in `.github/json_schema/` directory
    5. ✅ Reload VS Code window: `Ctrl+Shift+P` → "Developer: Reload Window"
    
    ---
    
    ### Validation Errors on Valid YAML
    
    **Issue**: Red squiggly underlines on correct YAML syntax
    
    **Solutions**:
    
    1. ✅ Check YAML indentation (must use spaces, not tabs)
    2. ✅ Verify property names match schema exactly (case-sensitive)
    3. ✅ Check for required fields that may be missing
    4. ✅ Ensure enum values match allowed options exactly
    5. ✅ Reload schema cache: `Ctrl+Shift+P` → "YAML: Reload Schema Cache"
    
    ---
    
    ### No Autocomplete Suggestions
    
    **Issue**: Typing doesn't show suggestions
    
    **Solutions**:
    
    1. ✅ Trigger manually with `Ctrl+Space`
    2. ✅ Check if schema is associated with current file type
    3. ✅ Verify `yaml.completion` is enabled in settings
    4. ✅ Restart VS Code
    5. ✅ Check VS Code output panel for YAML extension errors: View → Output → Select "YAML Support"
    
    ---
    
    ### Schema Out of Date
    
    **Issue**: Schema doesn't reflect latest framework features
    
    **Solutions**:
    
    1. ✅ Pull latest changes from template repository (`snowflake-dbt-template`) or in this docs
    2. ✅ Contact framework team if schema is missing new features

---


## 📄 Full Schema Definitions

Below are the complete JSON schema files. You can expand each tab to view the full schema definition.

!!! note "Using These Schemas"
    These schemas are meant to be referenced in your VS Code settings or used programmatically for validation. See the configuration section above for setup instructions.

=== "EL Config Schema"
    
    **File**: `el_config_schema.json`
    
    ??? abstract "View Full Schema (Click to expand)"
        ```json
        --8<-- "docs/development_guidelines/json_schema/el_config_schema.json"
        ```

=== "DAGs Schema"
    
    **File**: `dags_schema.json`
    
    ??? abstract "View Full Schema (Click to expand)"
        ```json
        --8<-- "docs/development_guidelines/json_schema/dags_schema.json"
        ```

=== "DBT Project Schema"
    
    **File**: `dbt_project.json`
    
    ??? abstract "View Full Schema (Click to expand)"
        ```json
        --8<-- "docs/development_guidelines/json_schema/dbt_project.json"
        ```

=== "DBT YML Files Schema"
    
    **File**: `dbt_yml_files.json`
    
    ??? abstract "View Full Schema (Click to expand)"
        ```json
        --8<-- "docs/development_guidelines/json_schema/dbt_yml_files.json"
        ```

---

## 📞 Support

For questions or issues with JSON schema validation:

- **Central Framework Team**: Contact via Teams channel

---
