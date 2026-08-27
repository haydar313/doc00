
## 🌍 Why a New EL Framework?

Historically, each region developed its own method to **extract and load (EL)** data. This led to:

- Long onboarding and ingestion times  
- Inconsistent implementation across teams  
- Difficulties in standardization and governance  

The **goal** of the new EL framework is to **unify** and **streamline** how data is extracted and loaded across all regions—drastically improving **efficiency**, **quality**, and **governance**.

![EL Introduction Diagram](./images/el_intro_1.png)

---

### 🧭 Design Principles

The EL framework was built with key principles to meet both technical and organizational needs:

| Principle           | Description                                                                 |
|---------------------|-----------------------------------------------------------------------------|
| **Modular**         | Easily extendable to support new source types and destinations              |
| **Scalable**        | Capable of handling large volumes of data efficiently                       |
| **Fault-tolerant**  | Recovers gracefully from unexpected failures                                |
| **Easy to use**     | Minimal configuration required for simple onboarding                        |
| **Standardized**    | Provides a unified EL process for all regions                               |
| **Developer-friendly** | Simple to develop, debug, and maintain                                    |
| **Secure**          | Complies with corporate and industry security standards                     |
| **Integrated**      | Native support for DBT pipelines and output                                 |

💡 Additionally, the EL framework adheres to [data engineering best practices](el_best_practices_guide.md).

---

### 🏗️ Architecture Overview

The EL framework is composed of the following ecosystem components:

| Component      | Role                                                |
|----------------|-----------------------------------------------------|
| **GitHub**     | Code versioning and collaboration                   |
| **TeamCity**   | CI/CD pipeline for packaging, testing, and deploying |
| **Airflow**    | EL orchestration and job scheduling                 |
| **Kubernetes** | Execution environment for scalable processing       |
| **S3 / ADLS**  | Raw data and processed data storage                 |
| **Snowflake**  | Monitoring, metadata collection, and analytics      |
| **DLT**        | [Data Load Tool](https://dlthub.com/docs/intro) used for extraction and loading |

![EL Framework Architecture](./images/el_intro_2.png)

---

## 🧩 DBT Integration

The EL framework works **seamlessly** with DBT and provides:

- **Landingzone support**: EL writes raw data into a standard location for DBT to pick up.
- **Auto-generated configs**: Generates DBT configuration for standard layer models.
- **Pipeline orchestration**: After loading, the EL framework triggers DBT workflows automatically.

🔗 Learn more about the DBT framework [here](../elt_introduction.md).

---
