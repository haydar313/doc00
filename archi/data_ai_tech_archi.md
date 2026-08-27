

## 🌐 Global Architecture of Data and AI (draft)

![image](./data_ai_tech_archi.png)

Our Data & AI architecture is organized into two layers: **Data/AI Foundations** (the shared infrastructure that collects, stores, and processes data) and **Business Products** (the tools teams use to build solutions and gain insights). This guide helps you pick the right tool for your use case.

---

## 🏗️ Data/AI Foundations

These are the shared building blocks that power all business products. You don't interact with them directly in most cases, but understanding them helps you make better decisions.

### ❄️ Snowflake — The Central Data Warehouse

**What it does:** Stores, cleans, and organizes all company data in one place. Think of it as the single source of truth for structured data (tables, numbers, records).

**When to use it:**

- Your project needs access to clean, reliable company data
- You need to combine data from multiple sources (Databases, files, APIs, cloud systems)
- You want to run SQL queries on large datasets

**Who uses it:** Data engineers, analysts, and any tool that needs to read company data.

> Snowflake is the **starting point** for almost every data project. If your use case involves company data, it likely flows through Snowflake.

### 🧊 Apache Iceberg — Cross-Platform Data Sharing

**What it does:** Apache Iceberg is an open table format that allows multiple platforms (Snowflake, Databricks/Stell.AI, Foundry) to read the **same data** directly from cloud storage — without copying it. Think of it as a universal language that all our data platforms can understand.

**Why it matters:** Today, data is often duplicated across platforms to serve different consumers. Iceberg eliminates this duplication, reducing storage costs and ensuring everyone works with the same fresh data.

**When to use it:**

- Your data needs to be consumed by **more than one platform** (e.g., stored in Snowflake but also read by Databricks or Foundry)
- You want to **avoid duplicating data** across platforms
- You need an **open format** that is not locked to a single vendor

**Key things to know:**

- Each producer stores data in their own cloud storage (BYOB — Bring Your Own Buckets)
- Security is managed at the **storage level** (Azure RBAC / IAM)
- Snowflake-managed Iceberg tables are available today; Databricks and Foundry support is coming soon

**Skill level:** Medium — data engineers set up Iceberg tables; consumers use them transparently.

> For the full strategy and implementation details, see the [Open Table Format Strategy (Iceberg)](iceberg_strategy.md).

---

## 💼 Business Products

These are the tools available to teams for building solutions. Choose the one that best fits your use case.

### 📊 Power BI — Dashboards and Reporting

**What it does:** Creates interactive dashboards and visual reports so you can monitor KPIs, explore trends, and share insights with stakeholders.

**Best for:**

- Building dashboards to track business performance
- Creating recurring reports (weekly sales, monthly KPIs, etc.)
- Sharing visual insights with management or cross-functional teams
- Self-service data exploration by business users

**Not the right fit if:** You need to run advanced AI models, build applications, or automate complex workflows.

**Skill level:** Low to medium — business users can build dashboards with drag-and-drop.

---

### 🏭 Palantir Foundry — Self-Service Data Exploration and Advanced Analytics

**What it does:** Provides a platform where any user can explore, access, and analyze data through visual tools (Contour, Object Explorer) without needing to write code. Also supports advanced analytics for power users.

**Best for:**

- Exploring and browsing data without writing code (Data4All approach)
- Building data pipelines and transformations visually
- Collaborative data analysis across teams
- Advanced analytics that go beyond simple dashboards

**Not the right fit if:** You only need a simple dashboard (use Power BI) or you need to train custom AI/ML models (use Stell.AI).

**Skill level:** Low for exploration, medium for building pipelines.

---

### 🤖 GenAI Gateway — Production-Ready Generative AI

**What it does:** Provides secure, scalable access to large language models (LLMs) like Claude, Llama, Mistral, and Amazon Nova for production use cases. Acts as a managed gateway with built-in security, monitoring, and cost tracking.

**Best for:**

- Building production GenAI applications (chatbots, document analysis, summarization)
- Integrating LLMs into existing business applications
- Use cases that need enterprise-grade security, monitoring, and compliance
- RAG (Retrieval-Augmented Generation) applications that answer questions from your documents

**Not the right fit if:** You just want to quickly test an idea with GenAI (use GenAI Playground first).

**Skill level:** Medium to high — requires development skills (Python, APIs).

---

### 🧪 GenAI Playground — Quick Experimentation with AI

**What it does:** A sandbox environment where you can quickly test and experiment with generative AI models without writing code or setting up infrastructure.

**Best for:**

- Testing a GenAI idea before committing to full development
- Comparing different AI models for your use case
- Prototyping prompts and conversational flows
- Learning how generative AI works in practice

**Not the right fit if:** You are ready to deploy a production solution (move to GenAI Gateway).

**Skill level:** Low — no coding required.

> **Recommended approach:** Start with GenAI Playground to validate your idea, then move to GenAI Gateway when ready to scale and industrialize.

---

### 🕹️ Agent Gateway — Deploy AI Agents at Scale

**What it does:** Provides a scalable, secure platform for deploying AI agents across the organization. Simplifies and accelerates the onboarding of new agent-based use cases.

**Best for:**

- Deploying autonomous AI agents that perform tasks on behalf of users
- Use cases that require agents to interact with multiple systems or tools
- Scaling agent-based solutions across different teams or departments

**Not the right fit if:** You need a simple chatbot (use GenAI Gateway) or a basic dashboard (use Power BI).

**Skill level:** Medium to high — requires understanding of agent frameworks and development skills.

---

### ✨ Microsoft Copilot — Everyday Productivity Assistant

**What it does:** An intelligent assistant integrated into Microsoft 365 (Word, Excel, PowerPoint, Teams, Outlook) that helps users with daily tasks. Also allows creation of custom agents for specific workflows.

**Best for:**

- Summarizing emails, meetings, or documents
- Generating drafts, presentations, or spreadsheets from prompts
- Automating repetitive office tasks
- Building simple custom agents for team-specific workflows (e.g., onboarding assistant)

**Not the right fit if:** You need to process large datasets, build custom AI models, or integrate with non-Microsoft systems.

**Skill level:** Low — available to all employees through Microsoft 365.

---

### 🧠 Stell.AI — Custom AI and Machine Learning Development

**What it does:** A development platform (built on Databricks) for building custom AI use cases using Python, including traditional Machine Learning, Deep Learning, and GenAI applications.

**Best for:**

- Training and deploying custom Machine Learning models (prediction, classification, anomaly detection)
- Building advanced GenAI applications that need custom logic
- Data science experiments and model development
- Use cases that require full control over the AI pipeline (data prep, training, evaluation, deployment)

**Not the right fit if:** You only need a dashboard (use Power BI) or want to quickly test a GenAI prompt (use GenAI Playground).

**Skill level:** High — requires Python programming and data science skills.

---

### ⚙️ ServiceNow — Enterprise Process Management

**What it does:** Centralizes and streamlines enterprise processes such as IT service management, incident tracking, and workflow automation.

**Best for:**

- Automating IT and business workflows (approvals, ticketing, request management)
- Incident management and tracking
- Building service catalogs and self-service portals
- Integrating process automation across departments

**Not the right fit if:** You need data analytics, AI models, or dashboards.

**Skill level:** Low to medium — business users can create workflows; advanced configuration requires training.

---

## 🧭 How to Choose the Right Tool

Use this decision guide to find the best starting point for your use case:

| I want to... | Recommended Tool |
| --- | --- |
| Build a dashboard or report | **Power BI** |
| Explore company data without coding | **Palantir Foundry** |
| Quickly test a GenAI idea | **GenAI Playground** |
| Build a production GenAI application | **GenAI Gateway** |
| Deploy AI agents across the company | **Agent Gateway** |
| Train a custom ML or AI model | **Stell.AI** |
| Boost daily productivity (emails, docs) | **Microsoft Copilot** |
| Automate IT/business workflows | **ServiceNow** |
| Access clean, harmonized company data | **Snowflake** |
| Share data across multiple platforms without duplication | **Apache Iceberg** |

---

## 📋 Common Use Case Patterns

Here are typical scenarios and the recommended tool combination:

### "I want to build a report on sales performance"

1. Data comes from **Snowflake** (the data warehouse)
2. Build the dashboard in **Power BI**

### "I want to build a chatbot that answers questions from our documents"

1. Start with **GenAI Playground** to test prompts and model selection
2. Build and deploy with **GenAI Gateway** (using the RAG artifact for document retrieval)
3. Host the application on **Stell.AI** if custom processing is needed

### "I want to predict equipment failures using sensor data"

1. Data is collected and stored in **Snowflake**
2. Build and train the ML model in **Stell.AI**
3. Visualize results and alerts in **Power BI**

### "I want to let business users explore data on their own"

1. Make data available through **Snowflake**
2. Use **Palantir Foundry** for self-service exploration and analysis

### "I want to automate a repetitive office task"

1. Use **Microsoft Copilot** for tasks within Microsoft 365
2. Use **ServiceNow** for cross-system workflow automation

### "I need to share data between Snowflake and Databricks/Foundry without duplicating it"

1. Store data in **Snowflake** as Snowflake-managed **Iceberg** tables
2. Other platforms (Stell.AI/Databricks, Foundry) read the same data directly — no copy needed
3. See the [Iceberg Strategy](iceberg_strategy.md) for architecture details

---

## ❓ Need Help Choosing?

If you are unsure which tool fits your use case, reach out to the **Data & AI Solution Architecture team**. We can help you:

- Assess your use case requirements
- Recommend the right tool or combination of tools
- Connect you with the relevant platform team for onboarding
