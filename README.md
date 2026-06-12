# E-Commerce Sales Data Pipeline

A lot of e-commerce businesses still run on legacy ETL setups — fragmented pipelines, hard to scale, expensive to maintain, and spread across tools that don't talk to each other well. This project was built to solve that.

The idea was to take a traditional OLTP-based architecture and migrate it to a modern data lakehouse on Databricks — starting with a 3-month historical backfill, then setting up a fully automated daily incremental pipeline that keeps everything up to date without manual intervention.

---

## The problem with the old setup

Legacy architecture for e-commerce data typically looks like this: source systems feeding separate ETL jobs, data landing in siloed storage, limited ability to scale when data grows, and high maintenance overhead just to keep things running. Three specific issues this project addresses:

- Fragmented ETL with too much maintenance overhead
- Limited scalability and rising costs as data volume grows
- No unified platform — data spread across disconnected tools

Databricks as a data lakehouse solves all three. One platform for ingestion, processing, storage, orchestration, and dashboarding.

---

## What this project does

Pulls e-commerce sales data from an OLTP source, processes it through a Medallion architecture (Bronze → Silver → Gold), and serves it to a BI dashboard and Genie for querying. The pipeline covers:

- A one-time 3-month historical backfill to seed the Gold layer
- Daily incremental loads that automatically process new sales data end-to-end
- A flattened Gold view joining all fact and dimension tables for easy reporting

---

## Dataset

Public e-commerce dataset with the following tables:

- Brands, Categories, Products
- Customers
- Order Items (fact table)
- Date (dimension table for time-based filtering)

---

## Architecture

Data lakehouse on Databricks with Medallion layering:

| Layer | Purpose |
|---|---|
| Bronze | Raw data from source, loaded as-is with metadata columns added |
| Silver | Cleaned and standardised — nulls, duplicates, type conversions, trimmed strings |
| Gold | Business-ready tables, joined with CTEs, extra columns added for dashboard filtering |

Star schema underpins the Gold layer — order items as the central fact table, with products, brands, categories, customers, and dates as dimensions.

---

## Tech stack

- Databricks (Unity Catalog, Jobs, Genie)
- PySpark + Delta Lake
- SQL (CTEs for Gold layer joins)
- Databricks Dashboard

---

## Pipeline structure

```
ecommerce_pipeline/
├── setup/
│   ├── setup.py                  # Catalog and schema creation
│   └── utilities.py              # Shared config
├── medallion_processing/
│   ├── dim_bronze.py             # Load dimension CSVs to Delta tables
│   ├── dim_silver.py             # Clean and standardise dimensions
│   ├── dim_gold.py               # Join and enrich for reporting
│   ├── fact_bronze.py            # Load order items to Bronze
│   ├── fact_silver.py            # Clean order items
│   └── fact_gold.py              # Final Gold fact table with extra columns
└── orchestration/
    └── incremental_job/          # Databricks Job config for daily runs
```

---

## How the processing works

**Bronze** — dimension CSVs (brands, categories, products, customers, dates) are written from source into Spark DataFrames and saved as Delta tables. Metadata columns are added at this stage.

**Silver** — basic cleaning on each table: trimming leading/trailing whitespace, replacing characters, checking for duplicates, handling nulls, fixing negative values, converting data types. The goal is polished, consistent data.

**Gold (dimensions)** — CTEs are used to join products, brands, and categories into unified, business-ready tables. Extra columns are added here specifically to support filtering in the dashboard later.

**Gold (fact)** — order items joined with the date dimension table to enable quarter-level analysis. Everything is flattened into a single view with all columns from fact and dimension tables.

---

## Daily incremental load

Once the historical backfill is done, new sales files arrive daily. Databricks Jobs handles the automation:

- A trigger fires when new data lands
- The file runs through the full pipeline: Bronze → Silver → Gold
- The dashboard updates automatically — no manual steps

Tasks are chained in dependency order (Bronze → Silver → Gold) with parameters passed per task. This is the core scalability improvement over the legacy setup — the pipeline grows with data volume and runs without intervention.

---

## Dashboard and querying

A flattened Gold view joins all essential tables. This powers:

- **Databricks Dashboard** — multiple page views covering sales performance, marketing metrics, quarterly trends, and more. Example: net sales per quarter, pulling from the order items + date join in Gold.
- **Databricks Genie** — natural language querying directly against the Gold layer

---

## How to run it

1. Set up a Databricks workspace with Unity Catalog enabled
2. Upload raw data to a Databricks Volume under the source schema
3. Run `setup/setup.py` to create catalog and schemas
4. Run dimension notebooks (Bronze → Silver → Gold), then fact notebooks
5. Create the flattened Gold view in the SQL editor
6. Configure the Databricks Job for daily incremental runs

---

## Author

Sravya Velgapuri
[LinkedIn](www.linkedin.com/in/sravya-velgapuri9) | [GitHub](https://github.com/Sravyaraov)
