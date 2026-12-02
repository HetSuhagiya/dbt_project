# Olist E-commerce Analytics (dbt + BigQuery)

A layered dbt project that turns raw Olist e-commerce data into tested,
analysis-ready tables in BigQuery, with automated CI on every pull request.

<img width="1448" height="615" alt="Lineage" src="https://github.com/user-attachments/assets/83536e5f-a98a-4adb-b422-1fdf8ff04309" />
<img width="1448" height="615" alt="Lineage_2" src="https://github.com/user-attachments/assets/00073e6e-738e-473a-889c-86e2f4893ce9" />
<img width="1163" height="308" alt="Snapshot" src="https://github.com/user-attachments/assets/7180ea04-939f-40f9-80e6-70a57956932d" />


## Business questions
The marts answer:
- How do orders, revenue and average order value change month by month?
- How long do deliveries take, and how are they spread across speed buckets?
- Who are the repeat customers, and what is their lifetime revenue?

## Data
[Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
from Kaggle (about 100k orders, 2016-2018).![Uploading Lineage_2.png…]()

Seven raw tables are loaded into the BigQuery dataset `olist_raw`.

## Architecture
```
olist_raw (BigQuery)  ->  staging (views)  ->  marts (tables)  ->  dashboards
```

| Layer | Models | Purpose |
|---|---|---|
| Staging | `stg_olist__*` (7 models) | Rename, cast types, light cleaning only |
| Marts | `fct_orders`, `dim_customers`, `fct_monthly_sales` | Joined, business-ready tables |

Dashboards should read only the marts.

## What's in the project
| dbt feature | Where | Why |
|---|---|---|
| Sources | `models/staging/_sources.yml` | Declares raw tables |
| Incremental model | `fct_orders` | Merge on `order_id`, partitioned by date, 7-day lookback for late changes |
| Seed | `brazil_states` | State code to name and region lookup |
| Macro | `delivery_speed_bucket` | Reusable fast / standard / slow labelling |
| Snapshot | `snap_products` | Tracks product attribute changes (SCD Type 2) |
| Package | `dbt_utils` | Composite-key and range tests |
| Data tests | `_staging.yml`, `_marts.yml` | unique, not_null, relationships, accepted_values |
| Singular test | `assert_fct_orders_revenue_matches_items` | Revenue in the mart reconciles to raw order items |
| Unit test | `test_fct_monthly_sales_aggregation` | Checks monthly logic on invented rows |
| CI | `.github/workflows/dbt_ci.yml` | `dbt build` on every pull request |

## Design decisions
- **Grain:** `fct_orders` is one row per order. `dim_customers` is one row per
  `customer_unique_id`, because Olist creates a new `customer_id` for every order.
- **No fan-out:** items and payments are summed to one row per order before joining.
- **Excluded orders:** `fct_monthly_sales` leaves out canceled and unavailable orders.
- **Lookback trade-off:** the incremental model re-reads the last 7 days, so changes
  older than that are not picked up.
- **Snapshot:** Olist is a fixed dataset, so [I simulated one product change to demonstrate the snapshot].
- **Sparse start:** the first few months of 2016 contain very few orders.

## Problems my tests and CI caught
1. **Canceled orders inflated revenue.** My unit test for `fct_monthly_sales` failed because
   [what the bug was]. I fixed it by [fix].
2. **Seed header with spaces.** `state_code, state_name, region` passed in the dbt platform
   but failed in CI, because [the platform trimmed the spaces and dbt Core did not]. Fixed by [fix].
3. **Misplaced YAML.** Two tests were indented at model level, so they never ran. dbt showed
   "Did not find matching node" warnings. I moved them under `fct_orders` columns.
4. **Beta dbt in CI.** CI installed `dbt 1.13.0-b1`, so I pinned `dbt-core<1.13`.

## CI
On every pull request into `main`, GitHub Actions installs dbt on a clean runner,
connects to BigQuery with a service account (key stored as a GitHub secret), and runs
`dbt build` into a separate `dbt_ci` dataset.

<img width="885" height="357" alt="CleanShot 2026-12-02 at 9 35 13 PM" src="https://github.com/user-attachments/assets/0663125d-11a8-4c92-a48b-24d28750086d" />

## Run it yourself
```bash
pip install "dbt-core>=1.10,<1.13" "dbt-bigquery>=1.10,<1.13"
dbt deps
dbt build
```
Needs a BigQuery project with the raw tables in `olist_raw` and a `profiles.yml`.

## Next steps
- Synthetic ad-spend seed for ROAS and CAC
- Looker Studio dashboard on the marts
- `dim_products` built from the current snapshot rows
- Scheduled production job and branch protection
