# Lab 12 — Answers

## Part B

1. **pandas → SQL in `stg_sales.sql`**
   - `pd.to_datetime(errors="coerce")` → `try_cast(trim(order_date) as date)`
   - `fillna(0)` → `coalesce(try_cast(trim(quantity) as integer), 0)`
   - `drop_duplicates(order_id)` → `qualify row_number() over (partition by order_id ...) = 1`
   - drop negative quantity → `where quantity >= 0`

2. **244 → 241 rows.** `raw.sales` = 244, `staging.stg_sales` = 242, `dw.fact_sales` = 241.
   - `order_id 1011` appears twice in raw → dedup removes 1 (244 → 243)
   - `order_id 1241` has `quantity = -1` → filtered out (243 → 242)
   - `order_id 1242` has `order_date = 'not-a-date'` → kept in staging as NULL, but
     `fact_sales` has `where order_date is not null` (242 → 241)

   ```
   make sql Q="SELECT order_id, count(*) FROM raw.sales GROUP BY 1 HAVING count(*) > 1"
   make sql Q="SELECT order_id, order_date, quantity FROM raw.sales WHERE order_id IN (1241, 1242)"
   ```

3. **The warning** is `not_null_stg_sales_order_date` (1 row: order 1242). It is configured
   with `severity: warn` in `staging/schema.yml` because the bad date is a *known, handled*
   case — the row is excluded from `fact_sales` — so it should be reported but not stop the pipeline.

4. **Build order.** `{{ ref('stg_sales') }}` — every `ref()` / `source()` call tells dbt about a
   dependency, and dbt builds a DAG of models from them and runs them in that order.

## Part D

- **Scenario 1:** after `make new-day` the DAG succeeds and 2024-07 appears in the report — no code changed.
- **Scenario 2:** after `make break`, `dbt_test` turns red
  (`relationships_fact_sales_customer_id__customer_id__ref_dim_customer_`, customer 999).
  `report` and `export_csv` do **not** run, so nobody receives a report built on bad data.
- **Discussion:** yes — `dbt_run` had already written the orphan row into `dw.fact_sales` before
  `dbt_test` ran. `dbt build` runs each model's tests right after building it and skips the
  downstream models when a test fails, so bad data is stopped earlier. (Fully keeping it out of
  `fact_sales` would also need e.g. testing the staging model or filtering orphans in staging.)

## Part E — what was added

| # | File | What |
|---|---|---|
| 1 | `dbt/models/marts/mart_sales_region_month.sql` | revenue / orders / units per region per month |
| 2 | `dbt/models/marts/mart_top5_products_per_category.sql` | `ROW_NUMBER()` + `QUALIFY` top 5 per category |
| 3 | `dbt/models/marts/mart_revenue_growth.sql` | month-over-month change and % growth with `LAG()` |
| 4 | `dbt/models/marts/mart_top_customers.sql` | customers ranked by total spending |
| 5 | `dbt/models/marts/schema.yml` | `accepted_values` on `dim_product.category`, plus unique/not_null on two new marts |
| 6 | `dags/retail_pipeline.py` | `export_csv` task after `report` → `data/export/monthly_revenue.csv` |

`make test`: 23 tests, PASS=22 WARN=1 ERROR=0. `make run-dag`: all 6 tasks succeed.
