# Enterprise dbt + Databricks Medallion Architecture

## Overview

This project demonstrates an end-to-end Analytics Engineering solution using dbt Cloud and Azure Databricks following the Medallion Architecture.

The project implements enterprise development practices including:

- Bronze, Silver, and Gold layers
- Incremental models
- SCD Type 2 snapshots
- Data quality testing
- Documentation generation
- Git branching strategy
- Pull Requests
- Development and Production environments
- Production deployment jobs

---

# Architecture

```
CSV Seed Data
        │
        ▼
Bronze Models
(Raw Standardization)
        │
        ▼
Silver Models
(Business Transformations)
        │
        ▼
Gold Models
(Reporting Layer)
        │
        ├────────► Incremental Models
        │
        ├────────► Data Tests
        │
        ├────────► Documentation
        │
        ▼
Production Deployment
```

---

# Technologies

- dbt Cloud
- Azure Databricks
- Unity Catalog
- Delta Lake
- SQL
- Git
- GitHub
- Medallion Architecture

---

# Repository Structure

```
models/
    bronze/
    silver/
    gold/

snapshots/

tests/

macros/

seeds/

dbt_project.yml

schema.yml
```

---

# Features Implemented

## Bronze Layer

- Raw ingestion
- Basic cleansing
- Source standardization

## Silver Layer

- Business transformations
- Customer dimension
- Order fact preparation

## Gold Layer

- Reporting models
- Top Customers
- Sales by Day

## Incremental Models

Implemented incremental processing to efficiently process new records without rebuilding entire tables.

## SCD Type 2

Customer snapshots preserve historical attribute changes.

## Data Quality

Implemented dbt tests including:

- unique
- not_null
- relationships
- accepted_values

## Documentation

Generated dbt documentation and lineage automatically.

---

# Development Workflow

Feature branches were used for development.

```
feature/enterprise-dbt
        │
        ▼
Pull Request
        │
        ▼
Code Review
        │
        ▼
Merge into master
        │
        ▼
Delete Feature Branch
```

---

# Production Deployment

Created separate Production environment within dbt Cloud.

Production includes:

- Dedicated Connection Profile
- Production Job
- dbt build
- Documentation generation
- Automated deployment

---

# Build Commands

Development

```
dbt seed
dbt run
dbt snapshot
dbt test
```

Production

```
dbt build
```

Documentation

```
dbt docs generate
```

---

# Enterprise Concepts Demonstrated

- Medallion Architecture
- Incremental Models
- Slowly Changing Dimensions (Type 2)
- Data Quality Testing
- Data Lineage
- Production Deployments
- Git Workflow
- Pull Requests
- Environment Separation

---

# Lessons Learned

This project demonstrates how Analytics Engineering extends traditional SQL development by combining software engineering practices with modern cloud data platforms.

Key takeaways include:

- separating Development and Production environments
- using Git for version control
- implementing automated testing
- building reusable SQL models
- maintaining historical data with snapshots
- deploying production-ready pipelines

---

# Future Enhancements

- CI/CD with GitHub Actions
- Scheduled Production Jobs
- Source Freshness Monitoring
- Additional Incremental Models
- Custom dbt Macros
- Advanced Data Quality Tests
- Semantic Layer Integration
