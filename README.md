# Databricks Ecommerce Project

A Databricks project for building an ecommerce analytics data pipeline using Unity Catalog and the medallion architecture: raw data in Bronze, cleaned data in Silver, and analytics-ready data in Gold.

## Current setup

The repository currently includes a Databricks setup notebook that:

- Creates the `ecommerce` catalog.
- Creates the `bronze`, `silver`, and `gold` schemas.
- Displays the schemas in the `ecommerce` catalog.

## Repository structure

```text
.
├── 01_Setup/
│   └── New Notebook 2027-01-01 18:03:36.ipynb
└── README.md
```

## Prerequisites

- A Databricks workspace with Unity Catalog enabled.
- A catalog, schema, or SQL warehouse environment with permission to create catalogs and schemas.
- Access to an interactive notebook compute environment.

## Getting started

1. Clone or import this repository into your Databricks workspace.
2. Open `01_Setup/New Notebook 2027-01-01 18:03:36.ipynb`.
3. Attach a compute resource and run all cells.
4. Confirm the setup by querying:

```sql
SHOW SCHEMAS IN ecommerce;
```

The setup creates the following objects:

```text
ecommerce
├── bronze
├── silver
└── gold
```

## Medallion architecture

| Layer | Purpose |
| --- | --- |
| **Bronze** | Store raw or lightly transformed source data. |
| **Silver** | Clean, validate, join, and standardize data. |
| **Gold** | Provide curated dimensions and facts for analytics and reporting. |

## Project status

This is an early-stage project. Catalog and schema initialization is complete, and ingestion, transformation, modeling, and reporting notebooks can be added next.

## Recommended next steps

- Rename the setup notebook with a descriptive name, such as `01_catalog_and_schema_setup`.
- Add raw ecommerce source data and a Bronze ingestion notebook.
- Create Silver data-quality transformations.
- Build Gold analytics tables and dashboards.
- Document source data, table schemas, refresh frequency, and ownership.
