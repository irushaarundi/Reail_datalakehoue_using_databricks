# Retail Data Lakehouse using Databricks

This project builds a retail data lakehouse on Databricks following the **medallion architecture**.

Raw retail data - transactions, products, stores, promotions, inventory snapshots, and daily foot traffic (CSV files in `data_source/`) - is ingested into the **Bronze** layer, then cleaned, validated, and standardized in the **Silver** layer. The **Gold** layer models the data into a star schema with dimension tables (date, product, store, promo) and fact tables (transactions, inventory snapshots, daily foot traffic), ready for analytics and BI. A dedicated test notebook runs quality checks on the Silver layer to ensure data reliability.

## Project structure

- `data_source/` - raw CSV source data
- `Scripts/bronze/` - Bronze layer ingestion (`bronze` notebook + `Bronze_Config.py`)
- `Scripts/silver/` - Silver layer cleaning and validation (one notebook per source)
- `Scripts/gold/` - Gold layer star schema (dimensions and facts)
- `test/` - data quality checks for the Silver layer

## What happens in each layer

### Bronze - Ingestion
The `bronze` notebook reads each raw CSV from `data_source/` (header + inferred schema, driven by the `Bronze_Config.py` ingestion config) and writes it as a Delta table into the `bronze` schema. Data is landed as-is, with no transformations applied.

### Silver - Cleaning & Standardization
Each source gets its own notebook that reads from Bronze and applies:
- **Trimming** leading/trailing whitespace from all string columns
- **Date normalization** - multiple date formats (`yyyy-MM-dd`, `dd/MM/yyyy`, ...) parsed into one standard date column
- **Text standardization** - title-casing store names and mapping inconsistent values (e.g. `Dwntwn Flagship` -> `Downtown Flagship`, `Lakeview Ctr` -> `Lakeview Center`) so each ID maps to exactly one name
- **Outlier handling** - unit prices more than 3x (or less than 1/3 of) the product's median price replaced with the median
- **Value mapping** - loyalty flags (`0/1` -> `no/yes`) and other coded values made human-readable
- **Column renaming** - to business-friendly names (e.g. `discount_pct` -> `applied_discount`, `unit_price` -> `applied_unit_price`)
- **Deduplication** - exact duplicate rows removed with a row-number window

Cleaned data is written as Delta tables into the `silver` schema (overwrite mode with schema evolution).

### Gold - Star Schema Modeling
Dimension tables are built from Silver - `dim_date`, `dim_product`, `dim_store`, and `dim_promo_calander` - each with surrogate keys. Fact tables (`fact_transtractions`, `fact_inventory_snapshot`, `fact_daily_foot_traffic`) are built by joining the Silver facts to the dimension surrogate keys (e.g. transactions join to the promo dimension on date range, store, and category). The result is an analytics-ready star schema in the `gold` schema for BI and reporting.

### Testing - Data Quality Checks
The `test/` notebook contains quality checks for the Silver layer and Gold layer to validate the cleaned data before it flows to Gold.

## Data pipeline structure

Raw CSVs live in the UC volume `workspace.bronze.store_sources` (`/Volumes/workspace/bronze/store_sources`) and flow through the layers as Delta tables in the `workspace` catalog:

```mermaid
flowchart LR
    subgraph Source["Data source (UC volume)"]
        CSV["Product.csv, store.csv, transtractions.csv,<br/>promo_calander.csv, inventory_snapshot.csv,<br/>daily_foot_traffic.csv"]
    end

    subgraph Bronze["Bronze schema (raw, as-is)"]
        B["bronze.product<br/>bronze.store<br/>bronze.transtractions<br/>bronze.promo_calander<br/>bronze.inventory_snapshot<br/>bronze.daily_foot_trafic"]
    end

    subgraph Silver["Silver schema (cleaned & standardized)"]
        S["silver.product<br/>silver.store<br/>silver.transtractions<br/>silver.promo_calander<br/>silver.inventory_snapshot<br/>silver.daily_foot_trafic"]
    end

    subgraph Gold["Gold schema (star schema)"]
        DIM["Dimensions:<br/>dim_date, dim_product,<br/>dim_store, dim_promo_calander"]
        FACT["Facts:<br/>fact_transtractions,<br/>fact_inventory_snapshot,<br/>fact_daily_foot_traffic"]
    end

    CSV -- "Bronze notebook + Bronze_Config.py<br/>(config-driven CSV -> Delta ingestion)" --> B
    B -- "cleaning notebooks<br/>(trim, dates, names, outliers, dedup)" --> S
    S -- "dimension notebooks<br/>(surrogate keys)" --> DIM
    S -- "fact notebooks<br/>(join to dimension keys)" --> FACT
```

In short:
1. **Ingest** - the Bronze notebook loops over `INGESTION_CONFIG` in `Bronze_Config.py`, reading each CSV and saving it as a Delta table in the `bronze` schema.
2. **Clean** - one notebook per table transforms the Bronze data and writes it to the `silver` schema.
3. **Model** - dimension notebooks build `dim_*` tables with surrogate keys, then fact notebooks join the Silver facts to those keys to build `fact_*` tables in the `gold` schema.
4. **Validate** - the test notebook runs quality checks on the Silver and Gold layers.

Each layer reads only from the layer above it, so any layer can be rebuilt by re-running its notebooks.

## CI/CD

The project uses **GitHub Actions** and **Databricks Asset Bundles** to check and deploy the pipeline automatically, so notebooks never need to be uploaded or started by hand.

### How it works

- **CI (Continuous Integration):** on every pull request and push, the code is linted with `ruff` (notebooks excluded) to catch errors before they reach Databricks.
- **CD (Continuous Deployment):** the Databricks Asset Bundle (`databricks.yml` + `resources/`) defines the whole workflow as code. The pipeline validates the bundle, deploys it to the workspace, and triggers the job.
- **Environments:** the `default` target is a development deployment, and the `prod` target is the production deployment.

```mermaid
flowchart LR
    A["Push / Pull request"] --> B["test<br/>(ruff lint)"]
    B -- "feature branch" --> C["deploy-dev<br/>(validate, deploy, run)"]
    B -- "main branch" --> D["deploy-prod<br/>(validate, deploy, run)"]
    C --> E["Databricks Workflow<br/>Bronze, Silver, Gold"]
    D --> E
```

### Pipeline jobs

| Job | Runs on | What it does |
|---|---|---|
| `test` | every PR and push | Sets up Python 3.11 and Java 17, installs dependencies, runs `ruff check` |
| `deploy-dev` | feature branch | Validates, deploys and runs the `default` (dev) target, loading notebooks from the feature branch |
| `deploy-prod` | `main` | Validates, deploys and runs the `prod` target, using the `production` environment |

### Databricks workflow

The deployed job runs the layers in dependency order: Bronze first, then the Silver notebooks in parallel, then the Gold dimensions, and finally the Gold fact tables once their dimensions are ready.

### Setup

1. Add two GitHub secrets under **Settings > Secrets and variables > Actions**: `DATABRICKS_HOST` and `DATABRICKS_TOKEN`.
2. Create a GitHub environment named `production` under **Settings > Environments**.
3. Commit `databricks.yml`, `resources/` and `.github/workflows/ci-cd.yml` to the branch you deploy from.
4. Validate locally before pushing:
   ```bash
   databricks bundle validate -t prod
   ```
5. Open a pull request into `main`. Merging triggers the production deployment.

### Branching flow

1. Work and test on a feature branch (deploys to dev).
2. Merge into `main` once the dev run passes (deploys to prod).<img width="2920" height="2200" alt="linkedin_lakehouse_funnel_updated" src="https://github.com/user-attachments/assets/bbdcb44f-e6f6-47ed-8c9a-04a63f275c51" />
