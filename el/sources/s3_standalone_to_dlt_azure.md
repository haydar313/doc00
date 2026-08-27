# **EL Framework – Cross-Cloud (AWS/Azure) Access Guidelines**

## **Introduction**

The **EL Framework** (DLT) enables seamless data extraction between **Azure Kubernetes Service (AKS) and AWS S3**. To ensure secure and structured access, this guide provides instructions on how to configure AWS IAM roles using **CloudFormation**.

!!! note "Information"
    To extract data from S3 to the Landing Zone of Snowflake Global (hosted in Azure), NO secret_key or access_key will be required after this setup.

This setup ensures that **Azure AKS workloads can assume an AWS IAM role** and access S3 securely. **IAM Role Stack** creates an **AWS IAM Role** that grants permissions to specific S3 buckets (and, optionally, a prefix path). Each stack provides access to a single S3 bucket (/data/path).

!!! warning "CloudFormation stack reusability"
    To enforce least privilege, each IAM Role Stack is designed for **exactly one S3 bucket and prefix and one sensitivity level**. The same CloudFormation template can be deployed multiple times within the same AWS account to create multiple IAM roles, each with distinct permissions for different S3 buckets/prefix or sensitivity levels

The IAM roles are configured to trust the Hub IAM roles directly, allowing for secure cross-cloud authentication without relying on OIDC providers.

## **Architecture Overview**

```mermaid
graph LR
  subgraph sg1[Central Infra Team]
      subgraph sg2[Azure AKS]
          A1[EL Workloads]
          A2[kubernetes<br/>serviceaccount]
      end
      
      subgraph sg3[AWS Hub Account]
          B1[Hub IAM Roles<br/>Staging/Production]
      end
  end

  subgraph sg4[Partner Team]
      subgraph sg5[AWS Account]
          C1[IAM Role]
          C2[S3 bucket]
      end
  end

  A1 --> A2
  A2 -.->|sts:AssumeRole| B1
  B1 -.->|Trust Relationship| C1
  C1 -.->|permission| C2
  
  style A1 fill:#e1f5fe
  style A2 fill:#e1f5fe
  style B1 fill:#f3e5f5
  style C1 fill:#e8f5e8
  
  classDef resp fill:#ffffff,stroke-width:2px,color:#000,stroke-dasharray: 5 5
  classDef cloud fill:#ffffff,stroke-width:1px,color:#000,stroke-dasharray: 3 3
  classDef azure_aks fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
  classDef aws fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
  classDef data fill:#e8f5e8,stroke:#388e3c,stroke-width:2px;

  class sg1,sg4 resp;
  class sg2,sg3,sg5 cloud;
  class A1,A2 azure_aks;
  class B1 aws;
  class C1,C2 data;
```

### **Authentication Flow**

1. **Azure AKS** Service Account assumes the **Hub IAM Role**
2. **Hub IAM Roles** are located in the **AWS Hub Account**
3. **Partner AWS Account** must trust the **Hub IAM Roles** to allow access to its **S3 Buckets**
4. **S3 Access** is granted based on the assumed role permissions

---

## **1. Deployment Overview**

Each **IAM Role Stack** is tied to a single S3 bucket and a prefix path. To enable access for multiple buckets, multiple deployments of the IAM Role Stack are required.

### **1.1 Prerequisites**

Before proceeding, ensure you have:

- **AWS Administrator Access** to deploy IAM roles.
  *(Note: If using a Stellantis AWS account, deploy using the provided automation role via AWS CLI as described in Section 2.3. The role usually follows this format: `role-{account_name}-{env}-automation`.)*
- **S3 bucket name and prefix path** for access.
- **Sensitivity level selection**:
    - **None**: No data sensitivity restrictions.
    - **c3**: Restricted data access.
    - **pi**: Personal Information compliance.

If needed, Kindly raise the drive IT request to Cloud adoption team with following items:

- High level architecture of the process
- Business Justification
- IAM role trusted entity information
- AWS account and azure subscription/Rg information
  
---

## **2. Deploying the CloudFormation Stack**

### **2.1 Download the CloudFormation Template**

Download the appropriate template for your environment:

#### **IAM Role Stack**
- **Staging Environment**: [Download Staging IAM Role Template](v2.1-cloudformation-cross-cloud-staging.yaml)
- **Production Environment**: [Download Production IAM Role Template](v2.1-cloudformation-cross-cloud-prod.yaml)

### **2.2 Deploying via AWS Console**

1. **Log in** to the AWS Management Console.
2. Navigate to **AWS CloudFormation**.
3. Click **Create stack → With new resources**.
4. Select **"Upload a template file"**, then click **Choose file** and select the IAM Role YAML file.
5. Click **Next**.
6. On the **Specify stack details** page, fill in the parameters:

   | Parameter Name             | Description                                                 | Example                                      |
   |----------------------------|-------------------------------------------------------------|----------------------------------------------|
   | **IAMRoleName**            | Name of the IAM role to be created                          | `stla-rol-dpm_framework-prod-{custom_name}`  |
   | **ExternalId**             | Custom External ID identifier                               | `{custom_alphanumeric_string}`               | 
   | **PermissionBoundaryName** | (Optional) IAM permission boundary policy                   | `StlaPermissionBoundary`                     |
   | **DataSensitivity**        | Select: `None`, `-c3`, or `-pi`                             | Leave blank for `None`                       |
   | **S3Bucket**               | Name of the S3 bucket (not the ARN! just the name)          | `my-bucket`                                  |
   | **S3Prefix**               | S3 prefix within the bucket (if applicable)                 | `path/to/data`                               |
   | **AllowWriteAccess**       | Set to `true` to allow write permissions, otherwise `false` | `true`                                       |

7. Click **Next** and review the settings.
8. Check **"I acknowledge that AWS CloudFormation might create IAM resources."**
9. Click **Create Stack**.

### **2.3 Deployment via AWS CLI**

You can also deploy the stack using the AWS CLI:

```sh
aws cloudformation create-stack --stack-name EL-S3-Access \
  --template-body file://v2.1-cloudformation-cross-cloud-staging.yaml \
  --parameters ParameterKey=IAMRoleName,ParameterValue='stla-rol-dpm_framework-prod-{custom_name}' \
               ParameterKey=ExternalId,ParameterValue='{custom_alphanumeric_string}' \
               ParameterKey=PermissionBoundaryName,ParameterValue='StlaPermissionBoundary' \
               ParameterKey=DataSensitivity,ParameterValue='' \
               ParameterKey=S3Bucket,ParameterValue='my-partner-bucket' \
               ParameterKey=S3Prefix,ParameterValue='path/to/data' \
               ParameterKey=AllowWriteAccess,ParameterValue=true \
  --capabilities CAPABILITY_NAMED_IAM
```

!!! note "Important"
    The CloudFormation templates now use Hub IAM roles for authentication instead of OIDC providers.  
    The `DataSensitivity` parameter controls which Hub IAM role to use. The parameter options are (in lowercase):  
    - `''`: Non sensitive (default)  
    - `'-c3'`: Uses the corresponding C3-restricted Hub role  
    - `'-pi'`: Uses the corresponding PI-compliant Hub role

!!! note "Tip"
    We recommend using the Bash or other Linux shell when executing AWS commands. Avoid running the commands in Windows CMD.

---

## **3. Understanding IAM Role Permissions**

The **IAM Role (`S3AccessRole`)** enables **Azure AKS workloads** to:

- ✅ **Assume the IAM role using AWS IAM role assumption.**
- ✅ **List, read, and access objects in the specified S3 bucket.**
- ✅ **Enforce access based on data sensitivity levels.**

The **trust relationship** is configured so that only workloads running inside EL workloads can assume the role via the Hub IAM roles. The Hub IAM roles are pre-configured with the necessary permissions to access the target S3 buckets.

---

## **4. Verifying Deployment and Sharing Access**

After deploying the stack:

1. Navigate to **AWS IAM → Roles**.
2. Search for the IAM Role using the name provided during stack creation.
3. Copy the IAM role ARN, which will look similar to:

    ```
    arn:aws:iam::<YOUR_ACCOUNT_ID>:role/stla-rol-dpm_framework-{env}-{custom_name}
    ```
4. Open the **Trust Relationships** tab to find the **External ID** that you set previously. It should look like this:
    ```
    "sts:ExternalId": "test-external-id"
    ```
5. Add this **IAM Role ARN** into your EL (DLT) project's `airflow/dags.yml` file.

    You also need to include the environment variables `DLT_PROJECT_AWS_ROLE_ARN` and `DLT_PROJECT_AWS_EXTERNAL_ID` in the [task configuration](../../dbt/user_guide/setup_pipeline.md#tasks-configuration). Example:

    ```yaml hl_lines="9 10 11" title="airflow/dags.yml"
    dags: 
      - dag_name: aws_s3_test
        tasks:
          - task_name: s3_standalone_parse
            command_type: el run
            config_yml_path: el/s3_standalone_parse.yml
            source_type: filesystem
            resource_name: parse_files
            custom_env_vars:
              DLT_PROJECT_AWS_ROLE_ARN: "arn:aws:iam::130805078521:role/stla-rol-dpm_framework-stage-testdltdata"
              DLT_PROJECT_AWS_EXTERNAL_ID: "test-external-id"
    ```

---

## **5. Managing and Revoking Access**

### **5.1 Updating Access**

- To modify permissions, update the CloudFormation stack with the new parameters.
- Navigate to **CloudFormation → Stacks → Select the stack → Update**.

### **5.2 Revoking Access**

To revoke access:

1. **Delete the CloudFormation stack**.
2. Confirm removal by checking **AWS IAM → Roles**.

---

## **6. FAQs**

### **Q1: Can I grant access to multiple buckets with one IAM Role Stack?**

No, each IAM Role Stack deployment is tied to a **single S3 bucket, prefix path and data sensitivity level combination**. For multiple buckets, deploy additional IAM Role Stacks.

### **Q2: How do I ensure minimal access permissions?**

- Define the **exact bucket and prefix path** when deploying the IAM Role Stack.
- Select the appropriate **data sensitivity level** to enforce the necessary restrictions.

### **Q3: How does Azure AKS assume this role?**

- The IAM role **trusts the Hub IAM roles** directly.
- Kubernetes workloads (EL workloads) in AKS assume the role via `sts:AssumeRole` using the appropriate Hub IAM role based on the data sensitivity level.

### **Q4: What CloudFormation commands can I use to manage IAM Role Stacks?**

Use the following AWS CLI commands to work with your CloudFormation stacks:

- **List all stacks**:
  ```bash
  aws cloudformation list-stacks
  ```

- **Describe a specific stack**:
  ```bash
  aws cloudformation describe-stacks --stack-name <your-stack-name-or-id>
  ```

- **Delete a stack**:
  ```bash
  aws cloudformation delete-stack --stack-name <your-stack-name-or-id>
  ```

---

## **7. Contact Information**

For any questions regarding access setup, permissions, or troubleshooting, please reach out to the Stellantis Infra Team (DAPL) at:  
📧 `lakehouseinfra@stellantis.com`

---

## 🔗 Related pages

- 🆕 New to the framework? Start with the [ELT Framework Introduction](../../elt_introduction.md).
- [EL Introduction](../introduction.md) — how Extract-and-Load works
- [Config YML file explained](../yaml_config_file_explained.md) — how every source is configured
- [Filesystem source](./filesystem.md) — the source these S3 roles enable
