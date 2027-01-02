# Databricks Ecommerce Project

A Databricks data-engineering project that builds an ecommerce analytics pipeline using Unity Catalog and the medallion architecture: raw data in Bronze, cleaned data in Silver, and analytics-ready data in Gold.

## Repository structure

```text
.
├── 01_Setup/
│   └── 01_catalog_schema_setup.ipynb
├── 1_medallion_processing_dim/
│   └── 1_dim_bronze.ipynb
└── README.md
```

## Medallion architecture

| Layer | Purpose | Current status |
| --- | --- | --- |
| **Bronze** | Store raw or lightly transformed source data. | Brand ingestion is implemented. |
| **Silver** | Clean, validate, join, and standardize data. | Planned. |
| **Gold** | Provide curated dimensions and facts for analytics and reporting. | Planned. |

## Prerequisites

- A Databricks workspace with Unity Catalog enabled.
- Permission to create a catalog and schemas, or existing Unity Catalog objects that match the project names.
- An interactive notebook compute environment.
- A Unity Catalog volume for raw ecommerce data.

The account or service principal running the notebooks also needs `USE CATALOG` and `USE SCHEMA` privileges, along with table and volume permissions in the relevant catalogs and schemas.

## Setup

### 1. Import the repository

Clone or import this repository into your Databricks workspace.

### 2. Create the project objects

Open `01_Setup/01_catalog_schema_setup.ipynb`, attach a compute resource, and run all cells. The notebook creates:

```text
ecommerce
├── bronze
├── silver
└── gold
```

Confirm the schemas by running:

```sql
SHOW SCHEMAS IN ecommerce;
```

### 3. Create the raw-data volume

The Bronze brand notebook reads CSV files from `/Volumes/ecommerce/source_data/raw/brands/`. Create the source schema and volume if they do not already exist:

```sql
CREATE SCHEMA IF NOT EXISTS ecommerce.source_data;
CREATE VOLUME IF NOT EXISTS ecommerce.source_data.raw;
```

Upload brand CSV files under:

```text
/Volumes/ecommerce/source_data/raw/brands/
```

## Run the Bronze pipeline

1. Open `1_medallion_processing_dim/1_dim_bronze.ipynb`.
2. Attach the same interactive compute resource used for setup.
3. Run all cells.

The notebook:

- Reads brand CSV files using an explicit Spark schema.
- Adds `_source_file` and `ingested_at` metadata columns.
- Writes the result to the Delta table `ecommerce.bronze.brz_brands`.

The table write currently uses overwrite mode, so rerunning the notebook replaces the existing table data.

Preview the result in SQL:

```sql
SELECT *
FROM ecommerce.bronze.brz_brands
LIMIT 20;
```

## Bronze table

| Column | Data type | Description |
| --- | --- | --- |
| `brand_code` | `INTEGER` | Unique brand identifier; does not allow null values. |
| `brand_name` | `STRING` | Brand name. |
| `category_code` | `STRING` | Brand category code; does not allow null values. |
| `_source_file` | `STRING` | Source file path added during ingestion. |
| `ingested_at` | `TIMESTAMP` | Timestamp when the row was ingested. |

## Troubleshooting

- **Catalog, schema, table, or volume permission denied:** Grant the required Unity Catalog privilege to the user or service principal running the notebook.
- **No files are found:** Confirm that the CSV files are in `/Volumes/ecommerce/source_data/raw/brands/` and that the volume path is valid.
- **Table schema or data is unexpected:** Check the CSV headers and values against `brand_schema` in the Bronze notebook.
- **Notebook fails because `ecommerce` is missing:** Run `01_catalog_schema_setup.ipynb` before the Bronze notebook.

## Project status

Catalog and schema initialization are implemented, along with Bronze ingestion for brand data. Silver transformations, Gold fact and dimension models, data quality checks, orchestration, and reporting have not been implemented yet.

## Recommended next steps

- Add more raw ecommerce data sources and corresponding Bronze ingestion notebooks.
- Add Silver validation and deduplication rules.
- Build Gold dimension and fact tables.
- Implement data quality checks and pipeline orchestration.
- Document source schemas, refresh frequency, data ownership, and expected service levels.
