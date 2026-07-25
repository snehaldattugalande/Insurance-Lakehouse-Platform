# 🏥 Production-Ready Insurance Lakehouse on Azure Databricks

## 📌 Overview

This project demonstrates the design and implementation of a **production-ready Insurance Lakehouse** using **Azure Databricks**, **PySpark**, **Delta Lake**, **Unity Catalog**, **Databricks Workflows**, **Auto Loader**, and the **Medallion Architecture (Bronze → Silver → Gold)**.

The solution simulates an enterprise insurance platform by ingesting data from multiple source systems, transforming it into trusted analytical datasets, building dimensional models, generating business KPIs, and visualizing insights through interactive Databricks dashboards.

The project follows industry best practices for scalable, reliable, and maintainable data engineering pipelines.

---

# 🚀 Key Features

- End-to-End Data Engineering Pipeline
- Medallion Architecture (Bronze, Silver, Gold)
- Incremental Data Ingestion using Auto Loader
- Unity Catalog for Data Governance
- Delta Lake for ACID Transactions
- Data Quality Validation
- Slowly Changing Dimension (SCD) Concepts
- Star Schema Dimensional Modeling
- Customer 360 Analytics
- Executive KPI Reporting
- Databricks Workflows for Orchestration
- Delta Live Tables (DLT)
- Performance Optimization
- Interactive Databricks Dashboards

---

# 🏗️ Architecture

## 🏗️ Solution Architecture

```mermaid
flowchart TB

    subgraph Sources["Insurance Source Systems"]
        A1[Customer Management System]
        A2[Policy Management System]
        A3[Claims Management System]
        A4[Payment Gateway]
    end

    subgraph Landing["Landing Zone (Unity Catalog Volumes)"]
        B1[Customer CSV Files]
        B2[Policy JSON Files]
        B3[Claims CSV Files]
        B4[Payments Parquet Files]
    end

    subgraph Bronze["Bronze Layer - Raw Data"]
        C1[Bronze Customer]
        C2[Bronze Policy]
        C3[Bronze Claims]
        C4[Bronze Payments]
    end

    subgraph Silver["Silver Layer - Cleansed & Standardized"]
        D1[Silver Customer]
        D2[Silver Policy]
        D3[Silver Claims]
        D4[Silver Payments]
    end

    subgraph Gold["Gold Layer - Business Model"]
        E1[Dim Customer]
        E2[Dim Policy]
        E3[Dim Date]
        E4[Fact Claims]
        E5[Fact Payments]
        E6[Customer 360]
        E7[Executive KPIs]
        E8[Dashboard Dataset]
    end

    subgraph Analytics["Reporting & Analytics"]
        F1[Databricks SQL]
        F2[Interactive Dashboards]
        F3[Business KPIs]
    end

    subgraph Governance["Platform Services"]
        G1[Unity Catalog]
        G2[Delta Lake]
        G3[Databricks Workflows]
        G4[Delta Live Tables]
        G5[Performance Optimization]
    end

    A1 --> B1
    A2 --> B2
    A3 --> B3
    A4 --> B4

    B1 --> C1
    B2 --> C2
    B3 --> C3
    B4 --> C4

    C1 --> D1
    C2 --> D2
    C3 --> D3
    C4 --> D4

    D1 --> E1
    D2 --> E2
    D3 --> E4
    D4 --> E5

    E1 --> E6
    E2 --> E6
    E3 --> E4
    E3 --> E5

    E4 --> E7
    E5 --> E7

    E6 --> E8
    E7 --> E8

    E8 --> F1
    F1 --> F2
    F2 --> F3

    G1 -.-> Bronze
    G1 -.-> Silver
    G1 -.-> Gold

    G2 -.-> Bronze
    G2 -.-> Silver
    G2 -.-> Gold

    G3 -.-> Bronze
    G3 -.-> Silver
    G3 -.-> Gold

    G4 -.-> Silver

    G5 -.-> Gold
```
## 🥉🥈🥇 Medallion Architecture

```mermaid
flowchart LR

A[Landing Zone]

A --> B[Bronze Layer]

B --> C[Raw Data Storage]

C --> D[Silver Layer]

D --> E[Data Cleansing]

E --> F[Data Validation]

F --> G[Business Rules]

G --> H[Gold Layer]

H --> I[Dimension Tables]

H --> J[Fact Tables]

I --> K[Customer 360]

J --> L[Executive KPIs]

K --> M[Dashboard Dataset]

L --> M

M --> N[Databricks Dashboards]
```

---

# 🛠️ Technology Stack

| Technology | Purpose |
|------------|----------|
| Azure Databricks | Data Engineering Platform |
| PySpark | Data Processing |
| SQL | Data Transformation |
| Python | ETL Development |
| Delta Lake | Lakehouse Storage |
| Unity Catalog | Governance & Security |
| Auto Loader | Incremental File Ingestion |
| Databricks Workflows | Pipeline Orchestration |
| Delta Live Tables | Data Quality |
| Databricks SQL | Analytics |
| Databricks Dashboards | Visualization |

---

# 📂 Project Structure

```
Insurance-Lakehouse-on-Databricks/
│
├── 01_Data_Generation/
│
├── 02_Bronze/
│
├── 03_Silver/
│
├── 04_Gold/
│
├── 05_DLT/
│
├── 06_Workflows/
│
├── Dashboards/
│
├── utilities/
│
├── Images/
│
├── README.md
│
└── LICENSE
```

---

# 📥 Source Systems

The project simulates data ingestion from multiple insurance systems.

- Customer Management System
- Policy Management System
- Claims Management System
- Payment Gateway

The source data is generated using PySpark and stored inside Unity Catalog Volumes before ingestion.

---

# 🥉 Bronze Layer

The Bronze layer stores raw ingested data without applying business transformations.

### Tables

- Bronze Customer
- Bronze Policy
- Bronze Claims
- Bronze Payments

### Features

- Auto Loader
- Incremental File Processing
- Schema Evolution
- Checkpointing
- Raw Data Preservation

---

# 🥈 Silver Layer

The Silver layer applies data cleansing and business transformation.

### Tables

- Silver Customer
- Silver Policy
- Silver Claims
- Silver Payments

### Transformations

- Duplicate Removal
- Null Handling
- Standardization
- Data Validation
- Business Rules
- Audit Columns

---

# 🥇 Gold Layer

The Gold layer provides analytics-ready datasets using dimensional modeling.

## Dimension Tables

- Dim Customer
- Dim Policy
- Dim Date

## Fact Tables

- Fact Claims
- Fact Payments

## Analytical Tables

- Customer 360
- Executive KPIs
- Dashboard Dataset

---

# ⭐ Dimensional Model


```
                 Dim Customer
                       │
                       │
Dim Date ─── Fact Claims ─── Dim Policy
                       │
                       │
                Fact Payments
```

---

# 🔄 Databricks Workflow

The complete ETL pipeline is orchestrated using **Databricks Workflows**.

![Workflow](bronze.png)

## Pipeline Flow

```
Bronze Customer
        │
Bronze Customer Auto Loader
        │
Bronze Policy Auto Loader
        │
Bronze Claims Auto Loader
        │
Bronze Payment Auto Loader
        │
Silver Customer
        │
Silver Policy
        │
Silver Claims
        │
Silver Payments
        │
Dim Customer
        │
Dim Policy
        │
Dim Date
        │
Fact Claims
        │
Fact Payments
        │
Customer 360
        │
Executive KPIs
        │
Dashboard Dataset
```

---

# 📊 Dashboards

The project includes interactive Databricks dashboards for business reporting.
![Dashboard](Dashboard.png)

### Executive Dashboard

- Total Customers
- Active Policies
- Total Premium
- Total Claims
- Revenue
- Payment Summary

### Customer Dashboard

- Customer Distribution
- State-wise Customers
- Customer Status

### Claims Dashboard

- Claims by Status
- Claims by Policy Type
- Claim Approval Rate

### Revenue Dashboard

- Premium Collection
- Payment Trends
- Revenue Analysis

---

# 📈 Business KPIs

- Active Policies
- Total Customers
- Total Premium Collected
- Total Claims
- Approved Claims
- Claim Approval Rate
- Total Payments
- Revenue
- Customer Distribution
- Policy Distribution

---

# ⚡ Performance Optimization

The project demonstrates several Delta Lake optimization techniques.

- OPTIMIZE
- VACUUM
- File Compaction
- Predicate Pushdown
- Partition Pruning
- Broadcast Join
- Adaptive Query Execution (AQE)
- Caching
- Efficient Data Layout

---

# ✅ Data Engineering Concepts Covered

- Incremental Data Ingestion
- Auto Loader
- Delta Lake
- Unity Catalog
- Medallion Architecture
- ETL Pipelines
- Data Quality
- Slowly Changing Dimensions (Concepts)
- Dimensional Modeling
- Star Schema
- Workflow Orchestration
- Delta Live Tables
- Dashboard Development
- Performance Tuning

---

# 💼 Skills Demonstrated

- Azure Databricks
- PySpark
- SQL
- Python
- Delta Lake
- Unity Catalog
- Auto Loader
- Databricks Workflows
- Delta Live Tables
- Data Modeling
- ETL Development
- Performance Optimization
- Dashboard Development
- Data Engineering Best Practices

---

# 🚀 Future Enhancements

- CI/CD using Azure DevOps
- Infrastructure as Code (Terraform)
- Automated Unit Testing
- Data Observability
- Data Lineage
- ML-based Claim Fraud Detection
- Real-time Streaming Pipelines
- Monitoring & Alerting

---

# 📚 Learning Outcomes

This project demonstrates the complete lifecycle of building an enterprise-grade data engineering solution, including:

- Data ingestion
- Data transformation
- Data quality implementation
- Lakehouse architecture
- Dimensional modeling
- Workflow orchestration
- Dashboard creation
- Performance optimization
- Production-ready project organization

---

# 👤 Author

**Snehal Galande**

Data Engineer | Azure Databricks | PySpark | SQL | Python | Delta Lake

If you found this project helpful, consider giving it a ⭐ on GitHub.
