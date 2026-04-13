# 📊 Sales Performance Intelligence Dashboard

> **An end-to-end enterprise sales analytics portfolio project.**
> Raw CRM data → PySpark ETL (Databricks) → SQL Server star schema → Power BI executive reporting.

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://python.org)
[![PySpark](https://img.shields.io/badge/PySpark-3.4%2B-orange.svg)](https://spark.apache.org)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-2019%2B-red.svg)](https://microsoft.com/sql-server)
[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-yellow.svg)](https://powerbi.microsoft.com)
[![Delta Lake](https://img.shields.io/badge/Delta%20Lake-2.4-teal.svg)](https://delta.io)

---

## 🎯 Business Problem

A high-growth B2B software company needed **executive-grade visibility** into sales performance across 12 sales representatives, 7 regional territories, and 8 product lines. Key challenges:

- **CRM data quality issues**: inconsistent region naming, missing dates, null fields
- **No single source of truth** for revenue, pipeline, and quota tracking
- **Slow, manual Excel reporting** — taking 2 days to produce weekly reports
- **No drill-through capability**: couldn't quickly diagnose which region or rep was underperforming

This project solves those problems with a production-ready analytics pipeline delivering **near real-time executive dashboards** with full drill-through capability.

---

## 🏗️ Solution Architecture

```
CRM CSVs (daily)
    ↓  Azure Data Factory (ingest)
    ↓  ADLS Gen2 — Raw/Bronze Zone
    ↓  Databricks PySpark (cleanse · validate · transform)
    ↓  Delta Lake — Curated/Gold Zone
    ↓  Azure SQL Database — Star Schema (fact + 6 dimensions)
    ↓  Power BI (DAX measures · drill-through · incremental refresh)
    ↓  Executives · Sales VPs · Reps
```

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for full Mermaid diagrams.

---

## 📁 Project Structure

```
sales-intelligence-dashboard/
│
├── data/
│   ├── raw/                        # Synthetic CRM CSVs (source data)
│   │   ├── crm_opportunities.csv   # 1,200 synthetic opportunities
│   │   ├── crm_customers.csv       # 200 synthetic accounts
│   │   ├── crm_activities.csv      # ~2,900 activity records
│   │   ├── ref_sales_reps.csv      # 12 sales reps with quotas
│   │   └── ref_products.csv        # 8 products with list prices
│   └── processed/                  # Intermediate outputs (gitignored)
│
├── etl/
│   └── pyspark/
│       ├── config.py               # Paths, thresholds, region maps
│       ├── utils.py                # Reusable helpers (DQ, Delta write, etc.)
│       └── etl_pipeline.py         # Main orchestration script
│
├── sql/
│   ├── ddl/
│   │   └── 01_create_star_schema.sql   # All CREATE TABLE statements
│   ├── procedures/
│   │   └── 02_load_dimensions.sql      # Upsert/MERGE stored procedures
│   └── views/
│       └── 03_reporting_views.sql      # Flattened analytical views
│
├── powerbi/
│   └── dax/
│       ├── measures.dax            # All DAX measures (copy into PBI Desktop)
│       └── drill_through_guide.md  # Page design + RLS + incremental refresh
│
├── scripts/
│   └── generate_synthetic_data.py  # Regenerate raw CSVs from scratch
│
├── docs/
│   ├── ARCHITECTURE.md             # Mermaid flow + ER diagram
│   ├── STTM.md                     # Source-to-target mapping tables
│   ├── DATA_DICTIONARY.md          # Column definitions and glossary
│   └── BUSINESS_KPIS.md            # KPI formulas, targets, benchmarks
│
├── tests/
│   └── test_etl_pipeline.py        # Unit tests for ETL transformations
│
├── .gitignore
└── README.md                       # This file
```

---

## 📊 Key Metrics Delivered

| Metric | Description |
|---|---|
| **Total Revenue** | Closed-won deal value for selected period |
| **YTD Revenue** | Year-to-date closed-won revenue vs same period last year |
| **Win Rate** | Won ÷ (Won + Lost) across all reps and regions |
| **Average Deal Size** | Mean revenue per closed-won opportunity |
| **Pipeline Value** | Weighted expected revenue from active opportunities |
| **Pipeline Coverage** | Open pipeline ÷ remaining quota (target: 3×) |
| **Quota Attainment %** | Rep revenue ÷ annual quota |
| **YoY Revenue Growth** | Revenue growth vs prior year, same period |
| **Avg Days to Close** | Sales cycle velocity for won deals |
| **Revenue by Region** | Geographic revenue breakdown with drill-through |
| **Revenue by Rep** | Individual rep performance with leaderboard |

---

## 🚀 Setup Instructions

### Prerequisites

| Tool | Version | Required For |
|---|---|---|
| Python | 3.10+ | Data generation script |
| Apache Spark + Delta Lake | 3.4+ | PySpark ETL (local testing) |
| Databricks Runtime | 13.3 LTS+ | Production ETL |
| SQL Server / Azure SQL DB | 2019+ | Dimensional model |
| Power BI Desktop | Latest | Report authoring |

---

### Step 1 — Generate Synthetic Data

```bash
# Clone the repository
git clone https://github.com/your-username/sales-intelligence-dashboard.git
cd sales-intelligence-dashboard

# Install Python dependencies
pip install -r requirements.txt

# Generate synthetic CRM CSVs
python scripts/generate_synthetic_data.py
# → Creates: data/raw/crm_opportunities.csv (1,200 rows)
#             data/raw/crm_customers.csv    (200 rows)
#             data/raw/crm_activities.csv   (~2,900 rows)
#             data/raw/ref_sales_reps.csv   (12 rows)
#             data/raw/ref_products.csv     (8 rows)
```

---

### Step 2 — Run PySpark ETL (Databricks)

1. Upload the `data/raw/` files to your ADLS Gen2 mount at `/dbfs/mnt/sales-intelligence/raw/`
2. Upload `etl/pyspark/` to your Databricks workspace repo
3. Update `STORAGE_ROOT` in `etl/pyspark/config.py` to your mount path
4. Run full load:
   ```bash
   python etl_pipeline.py
   ```
5. Run incremental (daily):
   ```bash
   python etl_pipeline.py --incremental --watermark=2024-01-15
   ```

**For local testing** (requires PySpark + Delta Lake installed):
```bash
pip install pyspark delta-spark
spark-submit --packages io.delta:delta-core_2.12:2.4.0 etl/pyspark/etl_pipeline.py
```

---

### Step 3 — Create SQL Star Schema

```sql
-- Run in order against your SQL Server / Azure SQL Database:
-- 1. Create database (if needed)
CREATE DATABASE SalesIntelligenceDB;

-- 2. Create schema + tables + indexes
-- Run: sql/ddl/01_create_star_schema.sql

-- 3. Create load procedures
-- Run: sql/procedures/02_load_dimensions.sql

-- 4. Create reporting views
-- Run: sql/views/03_reporting_views.sql

-- 5. Seed static dimensions
EXEC sales.usp_load_dim_date;
EXEC sales.usp_load_dim_stage;
EXEC sales.usp_load_dim_region;
```

---

### Step 4 — Load Data into SQL

After the PySpark ETL writes to Delta Lake, use **Azure Data Factory** or **SSIS** to:
1. Copy the curated Delta tables (or CSVs) into `stg.opportunities` staging table
2. Execute: `EXEC sales.usp_load_fact_sales;`

---

### Step 5 — Configure Power BI

1. Open **Power BI Desktop**
2. Connect to your **Azure SQL Database** (`Get Data → SQL Server`)
3. Import `sales.vw_sales_summary` as the primary table
4. Also import: `dim_date`, `dim_sales_rep`, `dim_region`, `dim_product`, `dim_stage`
5. Set relationships per the guide in [`powerbi/dax/drill_through_guide.md`](powerbi/dax/drill_through_guide.md)
6. Open the DAX editor and paste all measures from [`powerbi/dax/measures.dax`](powerbi/dax/measures.dax)
7. Create drill-through pages per the guide

---

## 🔄 Incremental Refresh Strategy

- **CRM delta feed**: ADF extracts records where `last_modified = CURRENT_DATE`
- **ETL filter**: `--watermark=YYYY-MM-DD` limits PySpark processing to new/changed rows
- **SQL MERGE**: `usp_load_fact_sales` upserts by `opportunity_id` — no duplicates
- **Power BI**: Incremental refresh keeps 3-year history, re-fetches last 7 days

This supports **near real-time executive visibility** with minimal compute cost.

---

## 📋 Assumptions

1. Raw CRM data lands in ADLS Gen2 as CSV files by **05:00 UTC daily**
2. Fiscal year starts **April 1** (FY2025 = April 2024 – March 2025)
3. All monetary values are in **USD**; multi-currency conversion not in scope
4. Region names in CRM can be dirty; standardisation is handled in ETL
5. `dim_sales_rep` is managed manually (low-change SCD Type 1)
6. Power BI Premium or PPU is required for incremental refresh feature
7. Row-Level Security isolates rep data in self-service mode

---

## 🧪 Running Tests

```bash
# Install test dependencies
pip install pytest pyspark delta-spark

# Run ETL unit tests
pytest tests/test_etl_pipeline.py -v
```

---

## 📄 Documentation

| Document | Description |
|---|---|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | End-to-end architecture and Mermaid diagrams |
| [`docs/STTM.md`](docs/STTM.md) | Source-to-target mapping for all tables |
| [`docs/DATA_DICTIONARY.md`](docs/DATA_DICTIONARY.md) | Column definitions and business glossary |
| [`docs/BUSINESS_KPIS.md`](docs/BUSINESS_KPIS.md) | KPI formulas, targets, and benchmarks |
| [`powerbi/dax/drill_through_guide.md`](powerbi/dax/drill_through_guide.md) | Power BI design guide |

---

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Storage | Azure Data Lake Storage Gen2 | Raw + curated data zones |
| Orchestration | Azure Data Factory | Scheduling, copy activities |
| Processing | Databricks (PySpark 3.4) | ETL, cleansing, transformation |
| Format | Delta Lake | ACID transactions, time travel |
| Warehouse | Azure SQL Database | Dimensional star schema |
| Reporting | Power BI Desktop + Service | Executive dashboards |
| Language | Python 3.10, T-SQL, DAX | ETL, SQL, BI measures |

---

## 📌 Portfolio Notes

- All data is **100% synthetic** — generated programmatically with no real company information
- Code is modular, documented, and production-ready with minimal edits for actual deployment
- The pipeline demonstrates the full **Medallion architecture**: Bronze → Silver → Gold
- ETL handles real-world data quality issues: dirty region names, nulls, type mismatches
- SQL uses **MERGE (upsert)** patterns for idempotent, safe incremental loads

---

*Built as a portfolio demonstration of enterprise data engineering and analytics capabilities.*
