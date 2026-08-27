# **EL Framework – Guidelines for Granting Access to Your S3 Buckets**

## **Introduction**

The **EL Framework** (DLT) requires access to partner S3 buckets to process data. To enable access securely, we provide an **AWS CloudFormation template** that partners can use to grant permissions to our infrastructure.

This guide will walk you through:

1. Deploying the CloudFormation stack to allow EL access.
2. Configuring access control based on **data sensitivity**.
3. Verifying and sharing the IAM role details with our team.

---

## **1. Deployment Overview**

Each **CloudFormation stack is specific to one S3 bucket and a prefix path**. If you have multiple S3 buckets or different data paths requiring access, deploy separate stacks accordingly.

### **1.1 Prerequisites**

Before proceeding, ensure you have:

- **AWS Account Administrator** access to deploy IAM roles.
- The **S3 bucket name and prefix path** that you want to grant access to.
- Your **chosen data sensitivity level**:
    - **None**: No sensitivity restrictions.
    - **C3**: Restricted access.
    - **PI**: Personal information data.

---

## **2. Deploying the CloudFormation Stack**

Follow these steps to deploy the stack and grant access to your S3 bucket.

### **2.1 Download the CloudFormation Templates**

To get started, download the appropriate CloudFormation template based on your environment:

- **For Staging & Production Environment**: [Download CloudFormation Template](v1.0-cloudformation-same-cloud-all-envs.yaml)

### **2.2 Using AWS Console**

!!! note "Using AWS Console"
    This method should be used only if the role assumed by your user has the rights to create a CloudFormation stack. Otherwise, use the automation IAM role for the AWS Stellantis account.


1. **Log in** to your AWS account.
2. Navigate to **AWS CloudFormation**.
3. Click on **Create stack → With new resources**.
4. Select **"Upload a template file"**, then upload the provided CloudFormation YAML file.
5. Click **Next**.

### **2.3 Configuring Stack Parameters**

On the **Specify stack details** page, fill in the parameters:

|Parameter Name|Description|Example|
|---|---|---|
|**IAMRoleName**|(Optional) Name of the IAM role to be created|`EL-framework-S3-access-{custom_name}`|
|**ExternalId**|Custom External ID identifier|`{custom_alphanumeric_string}`|
|**PermissionBoundaryName**|(Optional) Name of the permission boundary policy. Leave empty if not Stellantis AWS account.|`StlaPermissionBoundary`|
|**DataSensitivity**|Select the sensitivity level: `None`, `-C3`, or `-PI`|`-PI`|
|**S3Bucket**|Name of the S3 bucket with prefix path to allow access|`my-partner-bucket/data/`|
|**AllowWriteAccess**|Set to `true` to allow write permissions, otherwise `false`|`true`|

6. Click **Next** and review the settings.
7. Check **"I acknowledge that AWS CloudFormation might create IAM resources."**
8. Click **Create Stack**.

### **2.4 Deployment via AWS CLI**

If you prefer using the AWS CLI, run the following command:

```sh
aws cloudformation create-stack --stack-name EL-S3-Access \
  --template-body file://v1.0-cloudformation-same-cloud-all-envs.yaml \
  --parameters ParameterKey=IAMRoleName,ParameterValue=acct-na-9212-edl-EL-framework-S3-access-{custom_name} \
               ParameterKey=ExternalId,ParameterValue='{custom_alphanumeric_string}' \
               ParameterKey=PermissionBoundaryName,ParameterValue=StlaPermissionBoundary \
               ParameterKey=DataSensitivity,ParameterValue=-PI \
               ParameterKey=S3Bucket,ParameterValue=my-partner-bucket/data/ \
  --capabilities CAPABILITY_NAMED_IAM
```

---

## **3. Understanding IAM Role Permissions**

The deployed **IAM role (`S3AccessRole`)** allows the EL Framework to:

- ✅ **List and retrieve objects** from your specified S3 bucket.  
- ✅ **Assume roles from specific AWS accounts** that manage the EL Framework.  
- ✅ **Respect data sensitivity levels** to enforce security compliance.

The role’s **permissions are restricted to only the specified bucket and prefix path**. If access to additional paths is required, a new stack must be deployed.

---

## **4. Verifying Deployment and Sharing Access**

Once the CloudFormation stack is successfully created:

1. Navigate to **AWS IAM → Roles**.
2. Search for the IAM Role **(Name provided during stack creation)**.
3. Copy the IAM Role ARN, which will look like:
    
    ```
    arn:aws:iam::<YOUR_ACCOUNT_ID>:role/acct-na-9212-edl-EL-framework-S3-read-only
    ```
    
4. Add this **IAM Role ARN** into your EL (DLT) project's `airflow/dags.yml` file. It is required to add additional environment variable `DLT_PROJECT_AWS_ROLE_ARN` and `DLT_PROJECT_AWS_EXTERNAL_ID` to the [task configuration](../../dbt/user_guide/setup_pipeline.md#tasks-configuration). Example:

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
              DLT_PROJECT_AWS_ROLE_ARN: "arn:aws:iam::130805078521:role/Azure-EL-framework-S3-access-stg-testdltdata"
              DLT_PROJECT_AWS_EXTERNAL_ID: "test-external-id"
    ```

---

## **5. Managing and Revoking Access**

### **5.1 Updating Access**

- If you need to **modify permissions**, update the CloudFormation stack with the new parameters.
- You can do this via **CloudFormation → Stacks → Select Stack → Update**.

### **5.2 Revoking Access**

To revoke EL Framework access:

1. **Delete the CloudFormation stack** in AWS CloudFormation.
2. This will **remove the IAM Role and all associated permissions**.
3. Confirm deletion by checking **AWS IAM → Roles**.

---

## **6. FAQs**

### **Q1: Can I grant access to multiple buckets with one stack?**

No, each stack deployment is tied to a **single S3 bucket and prefix path**. If you need to allow access to multiple buckets, deploy additional stacks.

### **Q2: How do I ensure minimal access permissions?**

- Define the **exact bucket and prefix path** when deploying the stack.
- Select the appropriate **data sensitivity level** to apply necessary restrictions.

### **Q3: What if my security team requires additional compliance?**

- The **IAM permissions are strictly limited** to allow only `s3:GetObject`, `s3:ListBucket`, and `s3:GetBucketLocation`.
- If additional security controls are required, **custom policies can be added** at your discretion.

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
