# MetroEats | Revenue Performance & Data Quality

ALY6600 · Final Project Milestone 4 · Khanh Trung Le · BigQuery, dbt and Tableau

Which cuisines should MetroEats promote when a few unusually large orders can change the sales ranking? The January 2024 analysis ranked Salads first at $3,406.29. Removing quantity-99 lines from the calculation reduced sales to $853.08 and moved Salads to third. Indian cuisine moved into first place without any change in its sales. Review the flagged orders before allocating promotional spending.

[Dashboard](#tableau-dashboard) · [Setup](#reproduce-the-build) · [Testing](#testing-and-reconciliation) · [Limitations](#assumptions-and-limitations)

## Sources and design

The course export spans January 1, 2024 through February 4, 2025. The BigQuery source dataset is `aly6600-510219.ALY`. Each CSV maps to a table with the same base name.

| File | Grain and use |
|---|---|
| orders.csv | 5,011 lines with quantities, prices, repeated order details and descriptive attributes |
| customers.csv | One customer per ID with address and loyalty tier |
| restaurants.csv | One restaurant per ID with cuisine and commission |
| menu_items.csv | One item per ID with category, price and registered restaurant |
| drivers.csv | One driver per ID with vehicle and region |

Profiling exposed repeated customer and restaurant attributes. The 3NF design separated master records from orders and lines so one correction could update a single entity. The analytical pipeline reads the five exports directly. It organizes the same business entities around two reporting grains.

| Fact | Grain | Measures and purpose |
|---|---|---|
| fct_order_lines | 5,009 retained lines | Quantity, line revenue and flags for product analysis |
| fct_orders | 2,600 orders across all statuses | Revenue rolled up from lines, order count and one tip per order for AOV |

Both facts reference dim_customer, dim_restaurant, dim_driver, dim_date and dim_order_context through their corresponding surrogate keys. Only the line fact references dim_item. Adding revenue across both facts would count sales twice. Joining orders to lines before averaging would give larger baskets more weight.

## Pipeline and history

| Repository location | Contents |
|---|---|
| [dbt_project.yml](dbt_project.yml) | Project and profile name metroeats_dbt, materializations and paths |
| [Staging](models/staging) | Five source views and source definitions |
| [Intermediate](models/intermediate) | int_order_lines and int_orders |
| [Marts](models/marts) | Six dimensions and two facts |
| [Snapshot](snapshots/snap_customers.sql) | Customer history in the target dataset |
| [Tests](tests) | Three SQL assertions and descriptions |
| [Analyses](analyses) | Monthly cuisine ranks, running annual revenue and Salads growth |
| [Execution evidence](screenshots/screenshots) | Original dbt runs, queries and reconciliation screenshots |
| [Tableau evidence](docs) | Relationships, dashboard and three filter examples |

[View the original dbt lineage graph](screenshots/screenshots/01_dbt_dag.png).

The five staging views preserve the original sources. After deduplication, 62 of 5,009 lines were flagged. [int_order_lines](models/intermediate/int_order_lines.sql) tests quantity NOT IN (1, 2, 3). Quantity 99 is the observed example. The recorded measure uses the source line_total for delivered orders. Adjusted revenue retains only delivered lines with quantities 1–3. Missing quantities fail the custom test. Restaurant and item registration mismatches and customer city mismatches remain visible through flags.


The project uses source() for raw relations and ref() for model dependencies. This diagram summarizes the business flow. Generate dbt docs for the full dependency graph.

```mermaid
flowchart TD
 A[Five BigQuery sources] --> B[Five staging views]
 B --> C[int_order_lines]
 C --> D[int_orders]
 B --> E[snap_customers]
 E --> F[dim_customer]
 B --> G[Driver and restaurant]
 B --> K[Item]
 B --> F
 D --> L[Date and order context]
 C --> H[fct_order_lines]
 D --> I[fct_orders]
 F --> H
 F --> I
 G --> H
 G --> I
 K --> H
 L --> H
 L --> I
 I --> J[Tableau]
```

Staging standardizes labels, preserves ZIP codes as text and casts monetary values to NUMERIC. The intermediate views retain one copy of each exact record using a raw row hash. Repeated items with different quantities or discounts remain separate. MAX(tip_amount) retains one known tip per order and leaves entirely missing tips null. Left joins preserve transactions for key testing. The final eight models materialize as tables.

The first observed signup date is retained as Type 0. Type 1 updates restaurant details and customer contact fields in place. Customer location and loyalty use Type 2 so a later move does not reassign earlier sales. Without a reliable update timestamp, snap_customers checks city, state, zip and loyalty_tier by customer_id. Each version uses dbt_scd_id as customer_key. Orders match the version valid at order time, including the start and excluding the end.

The first observation on December 3, 2026 contained 200 current customers. The baseline starts at 1900-01-01 to cover earlier orders. Customer 5 was observed in Austin, TX 78704 with gold status. The baseline assumes those attributes applied in 2024. Historical addresses cannot be verified from this export.

## Reproduce the build

Use Git, Python 3.12 (original run 3.12.10), Google Cloud CLI and a BigQuery account with job creation, source read and target write permissions. The repository contains transformation code and evidence. The five course CSVs and Google credentials are external prerequisites. Tableau Desktop is needed only to recreate the interactive views.

### 1. Prepare the environment

The original repository is named for Milestone 3. For a downloaded Milestone 4 ZIP, extract it, open PowerShell beside dbt_project.yml and skip the first two commands. When using the original clone, copy the Milestone 4 files into its root before installing the requirements.

```powershell
git clone https://github.com/LETRUNGK2/ALY6600-Final-Project-Milestone-3.git
Set-Location ALY6600-Final-Project-Milestone-3
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
gcloud auth application-default login
```

### 2. Configure BigQuery

Check [sources.yml](models/staging/sources.yml). Use the existing ALY tables if authorized. Otherwise create ALY in your own project and import each CSV under the base name listed above. Skip the header, preserve ZIP codes as strings, use TIMESTAMP for order_datetime and integers for quantity. Check matching ID types across tables against the staging SQL. Confirm 5,011 rows in orders. Create an empty target dataset in the same region.

Create or merge this entry in `$HOME/.dbt/profiles.yml`. The identifiers below reproduce the original environment. Replace the project and dataset with an authorized development target and set location to match ALY. US is an example. The snapshot uses target.schema automatically. For another source project, change database in sources.yml. The three standalone analysis queries and the validation SQL below use explicit warehouse paths, so update those paths and the Tableau connection for any new target.

```yaml
metroeats_dbt:
  target: dev
  outputs:
    dev:
      type: bigquery
      method: oauth
      project: aly6600-510219
      dataset: metroeats_dw
      location: US
      threads: 4
```

### 3. Build and test from the repository root

```powershell
dbt debug
dbt parse
dbt run --select path:models/staging
dbt snapshot
dbt run
dbt test
dbt docs generate
dbt docs serve
```

Stop on errors. The initial staging run creates stg_customers before the snapshot reads it. The full run rebuilds staging as well as downstream views and tables. Inspect failures in logs/dbt.log and target/run. Stop the local documentation server with Ctrl+C. For subsequent refreshes use dbt build, then refresh Tableau.

Run [cuisine ranking](analyses/query_01_cuisine_ranking.sql), [running revenue](analyses/query_02_running_revenue.sql) and [monthly growth](analyses/query_03_monthly_growth.sql) separately in BigQuery after tests pass. The analyses do not materialize dashboard tables.

## Testing and reconciliation

The Milestone 3 run reported 15 models, one snapshot and 60 passing tests. The 13 uniqueness and 29 non-null checks protect keys and required fields. Four accepted-value tests check standardized categories. Eleven relationship tests catch unmatched dimension keys. Three custom SQL tests cover business rules including the adjusted revenue split. Inspect staging.yml, marts.yml and tests/schema.yml for annotations.

| Custom SQL test | Failure detected |
|---|---|
| [Adjusted revenue](tests/assert_adjusted_revenue.sql) | Missing quantity or status, an incorrect flag, adjusted value or revenue split |
| [Customer version](tests/assert_customer_scd_matches.sql) | An order falls into a gap or overlap in customer validity periods |
| [Fact reconciliation](tests/assert_fact_revenue_reconciliation.sql) | Missing orders or mismatched gross, delivered, adjusted or flagged totals per order |

[Original test summary](screenshots/screenshots/05_dbt_test_results.png) · [Fact reconciliation](screenshots/screenshots/09_revenue_reconciliation.png)

The original build contained 2,303 delivered orders among 2,600 orders. Run this check against the original export. Both rows should agree on dollars and differ in row count.

```sql
SELECT 'lines' AS grain, COUNT(*) AS n, SUM(delivered_gross_revenue) AS recorded,
 SUM(adjusted_delivered_revenue) AS adjusted, SUM(anomaly_delivered_revenue) AS excluded
FROM `aly6600-510219.metroeats_dw.fct_order_lines`
UNION ALL
SELECT 'orders', COUNT(*), SUM(delivered_gross_revenue),
 SUM(adjusted_delivered_revenue), SUM(anomaly_delivered_revenue)
FROM `aly6600-510219.metroeats_dw.fct_orders`
```

## Tableau dashboard

The dashboard is provided as screenshots. The live BigQuery connection uses the dbt marts in metroeats_dw. To recreate the model in Tableau Desktop, connect to Google BigQuery, sign in, select ALY6600 (aly6600-510219) and choose metroeats_dw. Drag fct_orders onto the logical canvas. Relate each dimension directly to the fact using the matching key on both sides. Use many-to-one cardinality from fact to dimension and Some records match on both sides.

| Dimension | Key | Reporting use |
|---|---|---|
| dim_customer | customer_key | Customer version, name and city |
| dim_date | date_key | Full Date for the monthly trend |
| dim_restaurant | restaurant_key | Cuisine |
| dim_driver | driver_key | Driver attributes available for further analysis |
| dim_order_context | order_context_key | Order status and payment attributes |

![Figure 1. Tableau relationships between the order fact and five dimensions](docs/schema.webp)

### Measures and views

Create four text worksheets using the first four expressions below. The warehouse already calculates the delivered amounts at order grain.

| Measure | Tableau expression |
|---|---|
| Recorded revenue | `SUM([Delivered Gross Revenue])` |
| Adjusted revenue | `SUM([Adjusted Delivered Revenue])` |
| Anomaly revenue | `SUM([Anomaly Delivered Revenue])` |
| Anomaly revenue % | `SUM([Anomaly Delivered Revenue]) / SUM([Delivered Gross Revenue])` |
| Recorded AOV | `SUM([Delivered Gross Revenue]) / SUM([Delivered Order Count])` |
| Adjusted AOV | `SUM([Adjusted Delivered Revenue]) / SUM([Delivered Order Count])` |

Use customer city, restaurant cuisine and order month as shared filters. Use year and month together to keep January 2024 and January 2025 distinct. Place the four KPIs above the two charts and the customer table below them.

![Figure 2. All cuisines, cities and months](docs/overview.webp)

| Business question | Tableau view | Finding |
|---|---|---|
| When did flagged quantities affect sales most visibly? | Plot recorded and adjusted amounts on one axis by continuous month of Full Date. | In August 2024 the two measures differed by $12,062.16, with $19,607.49 recorded and $7,545.33 adjusted. |
| Which cuisines lead after adjustment? | Pair horizontal bars by cuisine and sort by adjusted revenue descending. | Across the full period Sushi rose from sixth to second and BBQ fell from second to sixth. Review flagged orders before using the ranking to allocate promotions. |
| Which customers appear unusually valuable? | Group by customer ID and name. Show the top ten by recorded AOV alongside delivered count, adjusted AOV and anomaly revenue. | Ivy Vance (ID 92) averaged $450.47 recorded and $25.15 adjusted over 13 deliveries. Verify flagged lines before assigning high-value benefits. |

For a dynamic top ten, filter `RANK_UNIQUE([Recorded AOV], "desc")` to ranks 1–10, computing across Customer ID and Customer Name for each measure. Sort by recorded AOV descending. Use customer ID to distinguish customers who share a name. The same delivered order count is used for both averages. Ivy's recorded $5,856.11 and adjusted $326.96 both use 13 orders. Removing three affected orders entirely would produce $28.67 and discard valid items.

### Reproduce the cuisine filter test

Clear all filters, then select salads under Cuisine while leaving city and month at All. Compare the KPI values below and confirm the monthly series, cuisine bars and customer ranking change together.

| Selection | Recorded | Adjusted | Flagged | Flagged share |
|---|---:|---:|---:|---:|
| All | $161,084.47 | $86,168.20 | $74,916.27 | 46.51% |
| Salads | $22,135.85 | $9,998.45 | $12,137.40 | 54.83% |

![Figure 3. Salads filter applied across all dashboard views](docs/salads.webp)

The flagged share for Salads exceeds the overall share by 8.32 percentage points. Ana Stone leads the filtered table with one delivery worth $2,211.66. The entire amount is flagged, so adjusted AOV is $0.00. This illustrates why the order count and the flagged amount should accompany customer rankings.

### Month and city filter checks

Reset all controls to All between selections. Both selections changed the KPI cards, cuisine comparison, time series and customer ranking. In each case recorded revenue equals adjusted revenue plus flagged revenue.

| Selection | Recorded | Adjusted | Flagged | Flagged share |
|---|---:|---:|---:|---:|
| August 2024 | $19,607.49 | $7,545.33 | $12,062.16 | 61.52% |
| Austin customers | $40,606.15 | $16,628.35 | $23,977.80 | 59.05% |

![Figure 4. August selection and single-month marks](docs/august.webp)

August occurs only once in this export. The two dots represent one observation per revenue measure. The screenshot shows only the month name. For year-specific comparisons, filter on DATETRUNC('month', [Full Date]) as a discrete exact date formatted MMM yyyy. Verify that January 2024 and January 2025 appear separately.

![Figure 5. Austin customers across all cuisines and dates](docs/austin.webp)

Austin’s flagged share exceeds the overall share by 12.54 percentage points. Review the flagged orders before using recorded spending to allocate local promotions. The Austin total reflects customer city, irrespective of restaurant location.

## Assumptions and limitations

- Quantity 99 is a review flag. Large legitimate purchases could be excluded. Retain recorded values for investigation.
- Exact duplicates may represent identical legitimate lines because the export lacks a reliable line ID. The raw Salads total of $22,143.84 includes a $7.99 suspected duplicate removed before the dashboard calculation.
- Gross sales exclude tips and do not establish profit. Restaurant cuisine follows the order restaurant. Item registration mismatches remain flagged.
- February 2025 covers four days. Exclude it from full-month comparisons.
- The August results match the Milestone 3 comparison. Austin figures come from Tableau and have been checked arithmetically. They have not been independently reconciled to a city-level warehouse query.
