# dbt Cloud + Azure Databricks Medallion Architecture Reference

## Overview

This repository is a personal reference and learning template for dbt Cloud and Azure Databricks Medallion Architecture patterns. It is not a client work sample and it is not intended to be copied as-is into a production implementation without adaptation.

The goal is to keep a practical set of patterns that can be revisited when a new business requirement arrives and translated into the appropriate ingestion, transformation, modeling, testing, and deployment approach for the real source system, grain, business rules, and platform.

---

## How I use this

When I get a new business requirement, the workflow is:

1. Pull up this repo as a pattern reference (not code to copy-paste as-is).
2. Match the requirement to one of the patterns below.
3. Rebuild the relevant models against the real source data, real grain, and real business logic.
4. Discard whatever doesn't apply — this is a menu, not a mandate.

---

## Architecture

```
                SOURCE SYSTEMS
                     │
                     ▼
              INGESTION / RAW
                     │
                     ▼
                BRONZE
          Source-aligned data
                     │
                     ▼
                SILVER
    Standardized / Clean / Conformed
         Reusable Business Data
                     │
      ┌──────────────┼──────────────┐
      ▼              ▼              ▼
   GOLD MART      GOLD MART      GOLD MART
    Finance       Operations       Sales
   Facts/Dims      Facts/Dims     Facts/Dims
      │              │              │
      ▼              ▼              ▼
   Semantic Model / Power BI / Analytics
```

In a real implementation, ingestion happens before dbt. dbt is part of the transformation and modeling layer, not the initial ingestion step. Silver should be reusable and conformed, while Gold marts are built from Silver for domain-specific analytics and may include dimensional models for BI consumption.

---

## Technologies

- dbt Cloud
- Azure Databricks
- SQL
- Git and GitHub
- Medallion Architecture
- Optional platform components such as Unity Catalog and Delta Lake in a broader Databricks environment

---

## Repository Structure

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

## Pattern Reference Map

| Layer | Purpose | Notes |
| --- | --- | --- |
| Bronze | Source-aligned standardization | Source-specific ingestion happens before dbt. dbt Bronze begins once data is available in a queryable raw or landing structure. The layer focuses on source-aligned data, minimal transformation, consistent naming and typing, metadata, and basic standardization. |
| Silver | Standardized and conformed business data | Applies reusable business logic, entity modeling, and conformance rules for downstream use. Silver should be reusable and not shaped around a single reporting requirement. |
| Gold | Domain-focused analytics marts | Builds reporting-ready models for domain-specific Gold marts and analytics consumption. Multiple Gold marts can reuse the same Silver entities, and Gold is where reporting-oriented dimensional models, star schemas, measures, and business-specific analytical structures may be created. |
| Snapshots | Historical change tracking | Use when the business requires historical state. Confirm the requirement, source behavior, unique key, and change-detection strategy before implementing SCD Type 2. |

The CSV seed files in this repository are demonstration inputs only. In a real implementation, source data may come from APIs, ERP systems, CRM systems, databases, files, cloud storage, or other enterprise platforms.

---

## Layer Notes

### Bronze Layer

The Bronze layer is not the ingestion layer. It works with data after it has already landed in the platform and is available for querying. The focus is on minimal transformation, source-aligned structure, consistent naming and typing, metadata, and basic standardization.

Production ingestion may be handled by tools such as:

- Azure Data Factory
- Databricks ingestion jobs
- Fivetran
- Python or API ingestion
- CDC
- other platform-native or enterprise ingestion tools

### Silver Layer

The Silver layer is where business meaning is clarified and reusable logic is organized around core entities such as customers, orders, products, and related facts. It should be standardized, clean, conformed, and reusable rather than shaped around a single reporting requirement. Multiple Gold marts can be built from the same Silver entities for different business domains.

### Gold Layer

The Gold layer is where reporting-oriented models are assembled for analytics consumption, dashboarding, and downstream semantic modeling. In this repository, some dimensional and fact-style models are still implemented in Silver as part of the tutorial’s original pattern, but for a new real-world implementation I would evaluate placing those dimensional models in Gold so Silver remains reusable and conformed. Layer names vary by organization, and the important thing is the responsibility of each layer: Gold marts are built from Silver for the analytical needs of each business domain, and consumers typically use Gold and semantic models rather than recreating logic directly from Silver.

---

## Implementation Notes

### Incremental Models

Incremental processing can be useful when it is supported by a reliable unique key and a clear change or watermark strategy. It should be used when it fits the workload and the data behavior.

### SCD Type 2

Use snapshots when the business requires historical tracking of changing attributes. Confirm the business requirement, source behavior, unique key, and change-detection strategy before implementing SCD Type 2. A Type 1 overwrite may be the correct choice when history is not required.

### Data Quality

dbt tests are useful for enforcing basic expectations around uniqueness, nullability, relationships, accepted values, and other integrity checks. They should be applied where they add value to the model contract.

### Documentation

dbt documentation and lineage are helpful for understanding model intent, dependencies, and downstream usage. They are most valuable when maintained alongside the models rather than treated as a one-time exercise.

---

## Development and Environment Guidance

Feature branches and pull requests are a practical way to keep changes reviewable and traceable. That said, the exact Dev/Test/Prod design should reflect the organization's scale, risk, deployment process, security requirements, and platform architecture.

Real production workloads should have appropriate environment isolation. That is an important production engineering practice, even though the exact shape of the environment model will vary by organization.

---

## Build Commands

Development

```bash
dbt seed
dbt run
dbt snapshot
dbt test
```

Production

```bash
dbt build
```

Documentation

```bash
dbt docs generate
```

---

## Lessons Carried Forward

This project is best treated as a decision framework rather than a rigid blueprint. A few practical lessons stand out:

- use SCD Type 2 only when historical state matters
- choose incremental processing only when a reliable unique key and change or watermark strategy exist
- use environment isolation appropriate to production risk and governance
- use Git and pull requests to preserve reviewability, rollback, and traceability
- design reusable Silver models around real business entities and reuse needs rather than abstract patterns alone

---

## Attribution

This repository builds on patterns and structure from [apostolos1927/dbtcloud](https://github.com/apostolos1927/dbtcloud).
