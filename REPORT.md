# Lab 12 — Data Pipeline Automation: Quick Report

**Student:** Fachry Alfareeza
**Repository:** https://github.com/FachryAlfareeza/lab12-pipeline-automation
**Detailed answers to the lab questions:** [ANSWERS.md](ANSWERS.md)

## 1. Environment (Part A)

I used **Option 2 (my own laptop)**: Docker Desktop on Windows 11 running the dev container image
`mcr.microsoft.com/devcontainers/python:3.12-bookworm`, set up with `.devcontainer/setup.sh`
(Airflow 3.4.0, dbt Core 1.12 + dbt-duckdb, DuckDB 2.0).

## 2. What I did and the results

| Part | Step | Result |
|---|---|---|
| B | `make el` | `raw.customers`, `raw.products`, `raw.sales` (244 rows) loaded into DuckDB |
| B | `make transform` | staging views + `dw` star schema built |
| B | `make test` | all tests pass, plus 1 expected **warning** (`not_null_stg_sales_order_date`) |
| C | `make run-dag` | `check_source_files → extract_load → dbt_run → dbt_test → report → export_csv` all **success** |
| D-1 | `make new-day` + run DAG | July 2024 appears in the report with **no code change** |
| D-2 | `make break` + run DAG | `dbt_test` **fails** (orphan `customer_id = 999`); `report` / `export_csv` are not run |
| D-2 | `make fix` + run DAG | all green again |
| E | homework | 4 new marts, 1 new test (+ 4 extra), 1 new DAG task — final: **23 tests, PASS=22 WARN=1 ERROR=0** |

### Part E deliverables

- `mart_sales_region_month.sql` — revenue, orders and units per region per month
- `mart_top5_products_per_category.sql` — top 5 products per category (`ROW_NUMBER()` + `QUALIFY`)
- `mart_revenue_growth.sql` — month-over-month growth (`LAG()`), e.g. 2024-02 **+130.03 %**, 2024-03 **−27.33 %**
- `mart_top_customers.sql` — top spender: Budi Santoso (Kalimantan), Rp 63,750,000
- New test: `accepted_values` on `dim_product.category` (Electronics, Furniture, Accessories),
  plus `unique`/`not_null` on `mart_revenue_growth.ym` and `mart_top_customers.customer_id`
- New DAG task `export_csv` after `report` → `data/export/monthly_revenue.csv` (53 rows)

## 3. Lessons learned

1. **Split the pipeline into steps.** In Practice 10 one script did everything. Now each step
   (extract-load, transform, test, report) is its own task. When the bad file arrived I could see
   right away that `dbt_test` failed, and I didn't have to read the whole script to find the problem.
2. **ELT: load the data first, clean it later.** `extract_load.py` copies the CSVs as text with no
   changes, and dbt does all the cleaning in SQL. The raw data is always kept, so I can rerun the
   cleaning or check where a row came from (`_source_file`).
3. **dbt works out the build order from `ref()`.** I never wrote "build `stg_sales` before
   `fact_sales`". dbt reads the `ref()` calls and decides the order itself. My four new marts ran in
   the right order without any extra setup.
4. **Data tests act like a gate.** The `relationships` test caught `customer_id = 999` and stopped
   the DAG before `report` and `export_csv`, so no wrong report went out. Choosing `warn` or `error`
   for each test is a business decision: a bad date that is already handled only needs a warning,
   but an orphan key must stop the run.
5. **Order matters: `dbt run` then `dbt test` is too late.** When the test failed, the bad row was
   already in `dw.fact_sales`. `dbt build` (tests each model right after building it and skips the
   models downstream of a failure) or testing at the staging layer would stop bad data earlier.
6. **Automation means no code change for new data.** Loading `sales_*.csv` with a wildcard meant the
   July file was picked up automatically. Airflow adds a schedule (`@daily`), retries (`retries=1`,
   but `retries=0` for tests because a failed data test won't fix itself) and a log for every run.
7. **Docker makes the environment the same everywhere.** The same image and `setup.sh` gave the same
   versions on my Windows laptop as in Codespaces. I didn't have to install Airflow on Windows,
   where it doesn't run natively.
8. **Window functions make analysis easier.** `QUALIFY ROW_NUMBER()` and `LAG()` handled top-N and
   growth in one query each. In pandas these needed `groupby` + `rank` / `shift`.

## 4. Problems / notes

- The project folder is mounted into the container, so every file I edit on Windows is used right
  away by the container (dbt, Airflow).
- `make reset` deletes the warehouse. Run `make pipeline` again (or trigger the DAG) to rebuild it.
