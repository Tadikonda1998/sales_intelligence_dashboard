# 📌 Portfolio Note & Usage Guidelines

> **For Recruiters, Hiring Managers, and Developers who want to use or adapt this project.**

---

## 🏢 About This Project — Industry Context

This project was built to demonstrate the kind of end-to-end data engineering and analytics work I perform in a **B2B SaaS / enterprise software sales environment**.

In the industry I work in, the core business challenge is giving sales leadership **real-time visibility** into revenue performance, pipeline health, rep productivity, and quota attainment — across multiple regions, product lines, and sales teams.

The typical tech stack in this space includes:

| Layer | Real-World Tools |
|---|---|
| CRM / Source | Salesforce, HubSpot, Microsoft Dynamics |
| Ingestion | Azure Data Factory, Fivetran, Airbyte |
| Storage | Azure Data Lake Gen2, AWS S3, Databricks DBFS |
| Processing | Databricks (PySpark), dbt, Azure Synapse |
| Warehouse | Azure SQL, Snowflake, BigQuery, Synapse Analytics |
| Reporting | Power BI, Tableau, Looker |

---

## 🔒 Why Synthetic Data?

> **The original project was built against real CRM data from a confidential enterprise environment.**

Due to strict data confidentiality agreements and company policy, **no real customer, revenue, pipeline, or employee data can be shared publicly.**

To make this work shareable as a portfolio piece while preserving the full technical depth, I:

1. **Recreated the exact same schema** — every table, column, data type, and relationship is identical to the production model
2. **Generated synthetic but realistic CRM data** using a custom Python script (`scripts/generate_synthetic_data.py`) that mimics real-world patterns including:
   - Dirty/inconsistent region names (as seen in real CRM exports)
   - Realistic discount patterns, deal sizes, and sales cycle lengths
   - Proportional stage distribution matching typical B2B sales funnels
   - Intentional data quality issues (nulls, type mismatches) that the ETL pipeline handles
3. **Preserved all business logic** — ETL transformations, DQ rules, DAX measures, and SQL procedures are identical to production patterns

The synthetic dataset is seeded (`random.seed(42)`) so results are fully reproducible.

---

## 👤 Who This Is For

| Audience | What You'll Find Here |
|---|---|
| **Recruiters / Hiring Managers** | Evidence of full-stack data engineering: pipeline design, data modelling, SQL, PySpark, Power BI |
| **Data Engineers** | Reusable PySpark patterns: region standardisation, DQ checks, Delta Lake upserts, incremental refresh |
| **Analytics Engineers** | Star schema design, DAX measure library, Power BI drill-through patterns |
| **Students / Learners** | A commented, end-to-end reference project for the modern data stack |

---

## 🚀 How to Use This Project on GitHub

### Option A — Use It As-Is (Portfolio Reference)

Just browse the code. Everything is documented and self-explanatory. Start here:

```
README.md                  ← Start here for architecture overview
docs/ARCHITECTURE.md       ← Mermaid diagrams of the full pipeline
docs/STTM.md               ← Source-to-target mapping
etl/pyspark/etl_pipeline.py ← Core ETL logic
sql/ddl/01_create_star_schema.sql ← Star schema DDL
powerbi/dax/measures.dax   ← All DAX measures
```

---

### Option B — Fork & Run Locally

**Step 1: Fork the repository**
```
Click "Fork" → top right of this GitHub page
```

**Step 2: Clone your fork**
```bash
git clone https://github.com/YOUR-USERNAME/sales-intelligence-dashboard.git
cd sales-intelligence-dashboard
```

**Step 3: Install dependencies**
```bash
pip install -r requirements.txt
```

**Step 4: Generate the synthetic data**
```bash
python scripts/generate_synthetic_data.py
# Creates data/raw/*.csv — 1,200 opportunities, 200 customers, ~2,900 activities
```

**Step 5: (Optional) Run PySpark ETL locally**
```bash
# Requires Java 11+ and PySpark installed
spark-submit \
  --packages io.delta:delta-core_2.12:2.4.0 \
  etl/pyspark/etl_pipeline.py
```

**Step 6: Run the test suite**
```bash
pytest tests/test_etl_pipeline.py -v
# 25 unit tests covering cleansing, DQ, date logic, region mapping
```

---

### Option C — Adapt for Your Own CRM Data

If you want to **replace the synthetic data with your own source data**, here's exactly what to change:

#### 1. Replace the CSV files
Drop your own source CSVs into `data/raw/` matching these schemas:

| File | Required Columns |
|---|---|
| `crm_opportunities.csv` | opportunity_id, customer_id, product_id, sales_rep_id, region, sales_stage, deal_value, close_date, is_won, is_lost |
| `crm_customers.csv` | customer_id, company_name, industry, employee_count, annual_revenue, country |
| `ref_sales_reps.csv` | id, name, region, quota |
| `ref_products.csv` | id, name, category, list_price |

#### 2. Update region mapping (if needed)
Edit `etl/pyspark/config.py` → `REGION_LOOKUP` dict to match your territory names.

#### 3. Update storage paths
Edit `etl/pyspark/config.py` → `STORAGE_ROOT` to point to your ADLS/S3 mount.

#### 4. Update SQL connection
Edit the `EXEC` calls in `sql/procedures/02_load_dimensions.sql` to reference your staging table.

#### 5. Connect Power BI
Point Power BI to your Azure SQL Database and import `sales.vw_sales_summary`. Then paste the DAX measures from `powerbi/dax/measures.dax`.

---

## ⚙️ Tech Stack (What You Need)

### Minimum (to run locally and explore)
- Python 3.10+
- No cloud account required — synthetic data + local Spark is enough

### Full Production Stack
| Component | Service | Notes |
|---|---|---|
| Storage | Azure Data Lake Gen2 | Or AWS S3 / GCS |
| ETL | Databricks (Runtime 13.3 LTS+) | Or local PySpark |
| Warehouse | Azure SQL Database / SQL Server 2019+ | Or Snowflake with minor SQL tweaks |
| Reporting | Power BI Desktop + Premium/PPU | PPU required for incremental refresh |
| Orchestration | Azure Data Factory | For scheduling daily loads |

---

## 📐 Schema Overview (Quick Reference)

```
fact_sales (1,200 rows)
    ├── dim_date          (2,922 rows — 2020 to 2027)
    ├── dim_customer      (200 rows)
    ├── dim_sales_rep     (12 rows)
    ├── dim_product       (8 rows)
    ├── dim_region        (8 rows)
    └── dim_stage         (8 rows)
```

All tables follow a **star schema** (no snowflaking) for optimal Power BI query performance.

---

## ❓ FAQs

**Q: Can I use this code in my own portfolio?**
Yes — this project is shared openly for learning and portfolio purposes. Please don't represent it as entirely your own original work, but you are welcome to fork, adapt, and build on it.

**Q: Will the DAX measures work without modification?**
Yes, if your Power BI table/column names match the ones in this project. The main table is `fact_sales` and dimensions follow the `dim_*` naming convention.

**Q: Can I use this with Snowflake instead of SQL Server?**
Yes with minor changes. The main differences are: replace `SYSUTCDATETIME()` with `CURRENT_TIMESTAMP()`, replace `BIT` with `BOOLEAN`, and adjust `IDENTITY` columns. Everything else is standard SQL.

**Q: What if I want to add more dimensions (e.g., dim_channel)?**
Add the new dimension table in `sql/ddl/01_create_star_schema.sql`, add a FK in `fact_sales`, add the load procedure in `sql/procedures/`, and add a corresponding DAX measure in `powerbi/dax/measures.dax`.

---

## 📬 Contact

If you have questions about the project architecture, want to discuss the technical decisions, or are considering me for a role — feel free to reach out via GitHub Issues or LinkedIn.

---

*All data in this repository is 100% synthetic. No real customer, employee, or financial data is included.*
