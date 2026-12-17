# Mini #20 — SQL Data Lineage & Audit Trail Pack — Full Documentation

I am Muhammad Hashir. I built this project to answer one question every data team
gets asked sooner or later: if this column changes, what breaks?

The project models a small data warehouse. It records where every warehouse column
comes from, which reports read it, and whether the loads that filled it can be
trusted. Ten SQL queries then answer the questions a data team actually asks about
that model.

All data in this project is SAMPLE / DEMO data. The shop is fictional. I named it
"Noor Electronics". The systems, tables, loads, and every number are invented by me
for teaching. I do not claim any of it as real client data or real business data.
The SQL patterns are real. The business is not.

## 1. Overview

This is Mini #20 in my portfolio library. It is the lineage companion to Mini #15,
my advanced SQL patterns pack. Both use the same fictional shop, so the numbers stay
easy to compare.

Four source systems feed the warehouse: POS (point-of-sale tills in two branches),
WEB (website orders), SUP (a supplier price sheet shared as Excel), and XL (manual
Excel adjustments). They feed 5 staging tables, which feed 6 warehouse tables: 3
dimensions (`dim_customer`, `dim_product`, `dim_date`), 2 facts (`fact_sales`,
`fact_returns`), and 1 monthly aggregate (`agg_monthly_sales`). Six reports read the
warehouse.

The important idea is what the database holds. It does not hold sales rows. It holds
metadata about the warehouse: the systems, the tables, the 51 columns, the 33
column-level lineage edges between them, the 30 load runs, and the 6 reports with
the exact columns each report reads. Lineage is stored as data, in tables, so
questions about lineage become SQL queries instead of meetings.

Three gaps are planted in the SAMPLE data on purpose, and the queries are built to
find them:

1. One warehouse column has no source: `dim_product.product_name`.
2. One warehouse table is loaded but read by no report: `fact_returns`.
3. One audit row lies: run LR-08 is marked `success` but rejected 37 rows.

The deliverable is a small, complete pack: six SAMPLE CSVs, an 8-table SQLite
schema, ten SQL queries, three Python scripts (build, run, check), ten output
CSVs, a findings write-up, and 101 checks, all passing. Standard library only;
nothing to install. The built database is not in the repo. It rebuilds from
the CSVs and schema with one command.

## 2. Business problem

A warehouse grows quietly. One day someone asks a simple question and nobody can
answer it fast:

- Where does this KPI come from? Which systems and columns feed
  `fact_sales.net_revenue`?
- The supplier is changing `cost_price`. Which reports must be re-tested before the
  new prices go live?
- A till-feed price column is about to change. What breaks downstream, and who must
  check their report?
- Is there a warehouse column no system feeds, so nobody can say where its values
  come from?
- Are we loading a table every week that nobody reads?
- The audit table says last night's load succeeded. Did it? Did it quietly reject
  rows on the way?
- Which tables have not loaded in a week, so reports serve stale data?
- Which columns are copied as-is, and which are calculated? What exactly is the
  calculation?
- What does each report actually read?
- How complete is our lineage, table by table, as a score I can track?

Those ten questions are the ten queries in this pack, in order.

Three traps make them easy to answer wrongly. A success status is just a
string someone wrote; if the run rejected rows, data was lost and the status
hides it. A count over a join counts joined rows, not things, so a plain
`COUNT` makes a completeness score come out wrong. And lineage kept in a
document goes stale when the pipeline changes, while lineage kept in a table
can be queried, scored, and checked like any other data.

So the problem I set myself was this. Model the warehouse as data. Record every
column, edge, load, and report dependency. Answer the ten questions with SQL. Prove
every answer with a check script that recomputes the numbers from the raw files.

## 3. What it delivers

The project delivers a lineage model, ten queries, ten result files, a findings
write-up, and a 101-check verification script. The headline numbers, all verified
from the code and data, are:

| Measure | Value |
|---|---|
| Source systems | 4 (POS, WEB, SUP, XL) |
| Tables | 11 (5 staging, 6 warehouse) |
| Columns | 51 (22 staging, 29 warehouse) |
| Column-level lineage edges | 33 (19 pass-through, 14 calculated) |
| Table-level lineage edges | 11, derived from the column edges |
| Load runs | 30 (27 success, 2 failed, 1 partial) |
| Rows loaded / rejected | 18,598 / 57 |
| Reports | 6, reading 20 column links, 12 distinct columns |
| Report-table pairs | 13 |
| Orphan warehouse columns | 1 (`dim_product.product_name`) |
| Tables without a report | 1 (`fact_returns`) |
| Lying audit rows | 1 (LR-08, 37 rejected, marked success) |
| Stale tables (over 7 days) | 2 (`dim_date` 16 days, `fact_returns` 10) |
| Lineage completeness | 96.55% overall (28 of 29 columns) |
| Checks | 101 passing (`python3 src/checks.py`) |

The ten queries and their verified output sizes are:

| # | File | Question | Rows |
|---|---|---|---|
| 1 | `01_upstream_lineage_net_revenue.sql` | Where does `net_revenue` come from? | 4 |
| 2 | `02_downstream_impact_unit_price.sql` | What breaks if POS `unit_price` changes? | 4 |
| 3 | `03_orphan_columns.sql` | Which columns have no source? | 1 |
| 4 | `04_tables_without_reports.sql` | Which tables does no report use? | 1 |
| 5 | `05_load_run_audit.sql` | Which loads failed or lied? | 4 |
| 6 | `06_table_freshness.sql` | Which tables are stale? | 2 |
| 7 | `07_transform_inventory.sql` | Copied or calculated, and how? | 33 |
| 8 | `08_report_dependency_map.sql` | What does each report read? | 6 |
| 9 | `09_lineage_completeness.sql` | How complete is the lineage? | 6 |
| 10 | `10_change_request_cost_price.sql` | Supplier changes `cost_price` — re-test what? | 2 |

`outputs/lineage_findings.md` states the results in plain English with a fix
list. Section 11 summarises the same results.

## 4. Data

All data is SAMPLE / DEMO data. I wrote the six CSV files in `data/raw/` by hand.
There is no generator script and no random seed. The files are small enough to read
in full. A reader can check every edge and every load run by eye.

The sample window is 19 October to 18 November 2026, taken from the load runs
themselves: earliest run 2026-10-19, latest 2026-11-18. All dates are ISO
`YYYY-MM-DD`. Money columns are PKR where their descriptions say so. The full
dictionary is in `data/README.md`. This section records each file's shape.

### systems_SAMPLE.csv — 4 rows

One row per source system: `system_id`, `system_name`, `system_type`, `owner`,
`notes`. POS, WEB, SUP, and XL, all typed "Source system". Owners are fictional:
Ayesha Khan owns POS and XL, Bilal Ahmed owns WEB, Fatima Noor owns SUP.

### tables_SAMPLE.csv — 11 rows

One row per table: `table_id`, `table_name`, `layer`, `system_id`, `description`.
Five staging tables, raw as landed: `stg_pos_sales` and `stg_customers` from POS,
`stg_web_orders` from WEB, `stg_supplier_prices` from SUP, and
`stg_manual_adjustments` from XL. Six warehouse tables: `dim_customer`,
`dim_product`, `dim_date`, `fact_sales`, `fact_returns`, `agg_monthly_sales`.
Staging rows carry their owning `system_id`. Warehouse rows leave it empty, because
no single source system owns them.

### columns_SAMPLE.csv — 51 rows

One row per column: `column_id`, `table_name`, `column_name`, `data_type`, `is_key`,
`description`. The 51 columns split into 22 staging and 29 warehouse. By type: 33
INTEGER, 17 TEXT, and 1 REAL (`agg_monthly_sales.avg_unit_price`). Eleven columns
are marked as keys, one per table. The planted gap is marked in the description of
`dim_product.product_name` itself.

Warehouse column counts matter for the completeness score: `fact_sales` has 7
columns, `dim_product` and `agg_monthly_sales` have 5 each, and `dim_customer`,
`dim_date`, and `fact_returns` have 4 each. That is the 29.

### lineage_SAMPLE.csv — 33 rows

One row per column-level edge, source column to target column: `edge_id`,
`source_table`, `source_column`, `target_table`, `target_column`, `transform_type`,
`transform_rule`. Nineteen edges are pass-through, copied as-is or renamed. Fourteen
are calculated, and every calculated edge carries its formula in `transform_rule`.
There is no "cleaned" or "fixed" without a rule.

The 33 edges land on 28 distinct warehouse columns. Three targets have more than one
source. `fact_sales.quantity` and `fact_sales.unit_price` each come from both POS
and website, because the two feeds are unioned. `fact_sales.net_revenue` has four
source edges: quantity and unit price from both feeds. The one warehouse column with
no edge is `dim_product.product_name`. That is planted gap one.

### load_runs_SAMPLE.csv — 30 rows

One row per load run, the audit trail: `run_id` (LR-01 to LR-30), `table_name`,
`run_date`, `started_at`, `finished_at`, `rows_loaded`, `rows_rejected`, `status`,
`notes`. Only warehouse tables have runs. Of the 30, 27 succeeded, 2 failed, and 1
was partial. In total 18,598 rows loaded and 57 were rejected.

`fact_sales` dominates: 14 runs, 13 marked success, 16,374 rows loaded. The rest
load slower: `dim_customer` 4 runs, `dim_product` 4, `fact_returns` 3,
`agg_monthly_sales` 3, `dim_date` only 2. The lying row is LR-08: `fact_sales` on
2026-11-12, 1,180 rows loaded, 37 rejected, status `success`. Its own note admits
the problem.

### reports_SAMPLE.csv — 6 rows

One row per report: `report_id` (R1 to R6), `report_name`, `owner`,
`refresh_cadence`, `uses_tables`, `uses_columns`. The last two are
semicolon-separated lists. The reports are Daily Sales Dashboard (Daily), Monthly
Revenue Report (Monthly), and four Weekly reports: Customer Retention Report,
Product Margin Report, Executive KPI Summary, and Supplier Cost Watch. Each
fictional owner owns exactly two reports.

The reports read 20 column links, 3 to 4 columns per report, covering only 12
distinct columns. `fact_sales.net_revenue` is the most-read column: four of the six
reports read it. No report reads `dim_product.product_name`, and no report reads any
`fact_returns` column. That second fact is planted gap two.

### How the demo data was designed

I designed the data backwards from the questions: exactly one orphan column,
one dead table, and one lying audit row, so each query finds one of each, not
a pile. Two failed runs and one partial run give the audit query four rows in
three shapes. Two stale tables give freshness a real answer, and `dim_product`
sits exactly on the 7-day line. POS `unit_price` reaches five of six reports
while supplier `cost_price` reaches two, so the impact queries show a wide
blast radius and a narrow one side by side.

## 5. Architecture / pipeline

The pipeline is three small Python scripts and one schema file. There are no
third-party packages. `requirements.txt` says so in two comment lines. I verified
the pack on Python 3.12.3 with SQLite 3.45.1.

1. `src/build_db.py` reads the six SAMPLE CSVs and `sql/schema.sql` and builds
   `data/processed/lineage.db` from scratch. It deletes any existing database first,
   so a rebuild can never mix old and new rows. It prints each table's row count
   when it finishes.
2. `src/run_queries.py` rebuilds the database, runs the ten SQL files in order,
   writes one CSV per query into `outputs/` (header row included), and prints one
   line per query with its row count.
3. `src/checks.py` rebuilds the database again, re-runs all ten queries, and
   compares everything against expectations it re-derives from the CSVs and the
   database. It exits 1 on any failure. Section 9 describes it.

Two decisions carry the architecture. First, table-level lineage is derived, never
stored by hand. The builder fills `table_lineage` with the distinct source-to-target
table pairs taken from the column edges: 11 pairs. A table edge with no column edge
behind it would be a claim with no evidence, so the model makes that state
impossible. Reports work the same way. The loader splits `uses_columns` into the
`report_columns` junction table, and a report's table list is always derived from
its columns. The `uses_tables` list in the CSV is documentation for the reader. The
database never stores it, so the two lists cannot disagree inside the database.

Second, names become keys at load time. The CSVs speak in names, like `fact_sales`
and `net_revenue`, because names are what a human edits. The loader resolves every
name to its numeric id. A misspelled table or column name fails the build loudly
instead of loading a quiet wrong row. After loading, the builder counts every table
and asserts the counts equal the CSV counts, so the loader cannot silently drop a
row.

The database file is a build product. `.gitignore` excludes `*.db`, bytecode, and
virtual-environment folders. The repo ships the CSVs, schema, queries, and scripts.
Anyone can rebuild the exact database from those.

## 6. Database design

`sql/schema.sql` defines 8 tables. It turns on foreign keys, drops existing tables
in dependency order, then creates the schema fresh. It needs SQLite 3.30 or newer.

| Table | Rows | What it holds |
|---|---|---|
| `systems` | 4 | Source systems |
| `tables` | 11 | Staging and warehouse tables |
| `columns` | 51 | Every column in every table |
| `column_lineage` | 33 | Column-level edges |
| `table_lineage` | 11 | Table-level edges, derived at build time |
| `load_runs` | 30 | The load audit trail |
| `reports` | 6 | Reports |
| `report_columns` | 20 | Which report reads which column |

`systems` uses `system_id` (POS, WEB, SUP, XL) as its text primary key. Name, type,
and owner are required. `tables` uses an integer `table_id`, a unique `table_name`,
and a `layer` check constraint allowing only `staging` or `warehouse`. Its
`system_id` foreign key is empty for warehouse tables. `columns` has an integer
`column_id`, a required `table_id` foreign key, required name and type, an `is_key`
check allowing only 0 or 1, and a unique (`table_id`, `column_name`) pair, so one
table cannot list the same column twice.

`column_lineage` is the heart of the model. Each row is one directed edge: `edge_id`
primary key, required source and target table and column foreign keys, a
`transform_type` check allowing only `pass-through` or `calculated`, and a required
`transform_rule`. Every edge must say, in words, what happens to the value.

`table_lineage` is two foreign keys, `source_table_id` and `target_table_id`,
together the primary key. The 11 pairs are: `stg_customers` to `dim_customer`;
`stg_pos_sales` to `dim_product`, `dim_date`, and `fact_sales`;
`stg_supplier_prices` to `dim_product`; `stg_web_orders` to `fact_sales`;
`stg_manual_adjustments` to `fact_returns`; `dim_customer`, `dim_date`, and
`dim_product` to `fact_sales`; and `fact_sales` to `agg_monthly_sales`.

`load_runs` uses `run_id` (LR-01 to LR-30) as primary key, with a `table_id` foreign
key, ISO `run_date` text, HH:MM start and finish text, non-negative checks on
`rows_loaded` and `rows_rejected`, and a `status` check allowing only `success`,
`failed`, or `partial`. One rule is deliberately not a constraint: nothing stops a
`success` run from having rejected rows. That is the lesson of the pack. The audit
table stores any status the loader writes. The rule "rejected rows means not a
success" belongs in the loader, and query 05 is the test that proves whether the
loader enforces it. In the SAMPLE data, it does not, once.

`reports` holds `report_id` (R1 to R6), name, owner, and cadence, all required.
`report_columns` is the junction: `report_id` and `column_id`, together the primary
key, both foreign keys. Its 20 rows are the exact column-level dependency of every
report. Every report question is answered from it.

## 7. Transformation & analysis logic

Two kinds of logic live here: the transform rules recorded on the 33 edges, and the
analysis logic inside the ten queries.

### The transform rules

Nineteen edges are pass-through. Most say "Copied as-is". Three are renames:
supplier `cost_price` becomes `dim_product.supplier_cost`, and manual
`adjustment_date` and `adjusted_amount` become `fact_returns.return_date` and
`refund_amount`. Two record the union: website `quantity` and `unit_price` land in
the same `fact_sales` columns as the till values.

Fourteen edges are calculated, in four groups:

- Three surrogate keys: `dim_customer.customer_key` from `customer_id`,
  `dim_product.product_key` from `product_sku`, `fact_sales.sale_key` from
  `sale_id`.
- Three date parts from `sale_date`: `dim_date.date_key` as a YYYYMMDD integer,
  `month`, and `year`. The fourth date column, `full_date`, is a pass-through copy.
- Four edges into `fact_sales.net_revenue`, all with one rule: quantity x
  unit_price, summed over POS and website.
- Four monthly aggregates from `fact_sales`: `agg_monthly_sales.month_key` as YYYYMM
  from `date_key`, `total_quantity` as SUM(quantity), `total_revenue` as
  SUM(net_revenue), and `avg_unit_price` as AVG(unit_price), grouped by month and
  product.

The remaining warehouse columns are key copies. `fact_sales` takes `date_key`,
`customer_key`, and `product_key` from the dimensions, and `agg_monthly_sales`
copies `product_key` from `fact_sales`. Those edges are why the impact walk reaches
depth 2: a staging price flows into `fact_sales`, then into the monthly aggregate.

### The query patterns

Each query file opens with a comment header: the business question, the pattern, and
the expected result. A reader knows what the query should return before running it.

Queries 01, 02, and 10 are graph walks, recursive common table expressions over
`column_lineage`. Query 01 walks backwards from `fact_sales.net_revenue` to its
sources. Query 02 walks forwards from `stg_pos_sales.unit_price` to everything that
depends on it, joined to `report_columns` so each impacted column names the reports
that read it. Query 10 is the same forward walk with the starting column named once
in a `params` CTE. Change the two values there and it answers the change-request
question for any source column. I verified the retargeting: pointing query 10 at POS
`unit_price` returns the same five reports query 02 finds.

Queries 03 and 04 are absence checks using `NOT EXISTS`, scoped to the warehouse
layer on purpose. Staging columns are the roots of the graph; their source is the
source system itself, so they are not orphans. Staging tables are feeds, not report
sources, so they are never expected to have a report. The scoping is what makes
"exactly one row" meaningful instead of noise.

Query 05 is one `WHERE` clause for the three bad shapes: status `failed`, status
`partial`, or status `success` with `rows_rejected > 0`. A `CASE` labels each row
`FAILED RUN`, `PARTIAL RUN`, or `LYING SUCCESS ROW`.

Query 06 measures freshness against the data itself. The window end is
`MAX(run_date)` from `load_runs`, never a hard-coded date, so the query stays
correct on fresh data. A run counts as a load only if it is not `failed`. A table is
stale when its last good load is more than 7 days before the window end. Exactly 7
days is still fresh, which is why `dim_product` (last good load 2026-11-11, window
end 2026-11-18) stays out of the output. Days stale come from `julianday`
subtraction.

Query 07 is a straight read of `column_lineage`, one row per edge. Query 08
builds each report's table list with a correlated `GROUP_CONCAT` over a
`DISTINCT` subquery, because a report can read two columns from one table and
the table must appear once. The same ordered-subquery trick in query 02 keeps
report lists deterministic.

Query 09, the completeness score, carries the second trap. It counts distinct
columns with at least one incoming edge, divided by distinct columns in the table.
The `DISTINCT` is not decoration. `fact_sales` has 7 columns but 12 incoming edges,
because `quantity` and `unit_price` have two sources each and `net_revenue` has
four. A plain count over the join divides 7 by 12 and reports 58.33% for a fully
documented table. Counting distinct columns gives the honest score.

## 8. Outputs

`outputs/` holds eleven files: ten query result CSVs and the findings write-up.
Every CSV has a header row. Together the ten CSVs hold 63 result rows.

- `query_01_upstream_lineage_net_revenue.csv` — 4 rows. `net_revenue` comes from
  `quantity` and `unit_price` in `stg_pos_sales` (POS) and `stg_web_orders` (WEB).
  All four edges are calculated, all at depth 1: the sources are staging roots.
- `query_02_downstream_impact_unit_price.csv` — 4 rows. Depth 1:
  `fact_sales.unit_price` (pass-through) and `fact_sales.net_revenue` (calculated).
  Depth 2: `agg_monthly_sales.avg_unit_price` and `total_revenue`. The
  `reports_using_it` column names each column's readers. `net_revenue` alone touches
  four reports. `avg_unit_price` is read by no report, so its cell is empty. Five of
  six reports must be re-tested. Only Supplier Cost Watch is untouched.
- `query_03_orphan_columns.csv` — 1 row: `dim_product.product_name`, TEXT, with its
  planted-gap description.
- `query_04_tables_without_reports.csv` — 1 row: `fact_returns`, the dead table.
- `query_05_load_run_audit.csv` — 4 rows in date order. LR-06 failed 2026-11-10, POS
  export missing. LR-08 is the lying success, 2026-11-12. LR-22 failed 2026-11-15,
  18 supplier rows with negative `cost_price`. LR-28 was partial 2026-11-17, 2
  product keys missing from `dim_product`, so the monthly totals exclude them.
- `query_06_table_freshness.csv` — 2 rows. `dim_date` last loaded well 2026-11-02,
  16 days stale. `fact_returns` 2026-11-08, 10 days stale.
- `query_07_transform_inventory.csv` — 33 rows, one per edge, calculated first. The
  warehouse rule book on one page.
- `query_08_report_dependency_map.csv` — 6 rows with owner, cadence, tables used,
  columns used. Daily Sales Dashboard reads `dim_date`, `dim_product`, `fact_sales`.
  Supplier Cost Watch reads `dim_product` only. Of the 13 report-table pairs,
  `fact_sales` and `dim_product` each appear in four reports. `fact_returns` appears
  in none.
- `query_09_lineage_completeness.csv` — 6 rows, worst first. `dim_product` scores
  80.0 as stored in the CSV. The other five tables score 100.0.
- `query_10_change_request_cost_price.csv` — 2 rows. Supplier `cost_price` feeds
  only `dim_product.supplier_cost`, so only Product Margin Report and Supplier Cost
  Watch need re-testing.
- `lineage_findings.md` — the plain-English write-up: the three gaps, the other load
  problems, freshness, both change scenarios, and a fix list in priority order.

The CSVs are regenerated by `src/run_queries.py`. The findings write-up is
hand-written from the verified numbers; no script regenerates it (section 12).

## 9. Data-quality checks

`src/checks.py` rebuilds the database, runs all ten queries, re-derives every
headline number independently from the CSVs and the database, and compares the two.
It prints one PASS or FAIL line per check and exits 1 on any failure. It has 101
checks, all passing:

- Base counts, CSV against database: 6 checks.
- Base counts, exact values: 10 checks. Four systems, 11 tables, 5 staging, 6
  warehouse, 51 columns, 33 column edges, 11 derived table edges, 6 reports, 20
  report-column links, 30 load runs.
- The planted gaps, found exactly: 6 checks. One orphan, and it is `product_name`.
  One dead table, `fact_returns`. One lying row, LR-08 on 2026-11-12 with 37
  rejected rows.
- Query expectations: 5 checks for query 01, 4 for 02, 4 for 05, 5 for 06, 3 for 07,
  8 for 08, 4 for 09, 2 for 10. These pin exact sets, not just counts: the four
  `net_revenue` sources, the five reports a price change touches, failed runs LR-06
  and LR-22, partial LR-28, 16 and 10 days stale, the 19/14 transform split, each
  report's exact table set, the 80.00% and 96.55% scores, and the two reports a cost
  change touches.
- Load reconciliation: 6 checks. 18,598 loaded, 57 rejected, statuses 27/2/1, failed
  runs loaded 0 rows, `fact_sales` 16,374 rows in 13 successful runs, `fact_returns`
  125 rows in 3 runs.
- Graph integrity: 6 checks. Every table edge has a column edge behind it. Every
  edge points at real columns. Every warehouse column except `product_name` has a
  source. Every calculated edge has a non-empty rule. Every report reads at least
  one column. The 33 edges cover exactly 28 warehouse columns.
- Output files: 30 checks. Each output CSV exists, its header matches the live
  query, and its rows match row for row.
- Repo hygiene: 1 check that `.gitignore` covers the database, bytecode, and virtual
  environments.
- Self-count: 1 check that the suite ran exactly 101 checks, so the count claimed in
  the README cannot drift silently.

There is no inventory or file-count check in the suite. The only file-content check
is the `.gitignore` one. Adding this DOCUMENTATION.md therefore does not break the
suite, and I confirmed that by running the checks with this file in place.

I verified the pack two ways before writing this document: checks run in the
project as it stands (101 passing, no project file changed), and a clean copy
without the built database, rebuilt and regenerated from scratch (101 passing,
all ten regenerated CSVs byte-identical to the shipped ones). I also recomputed
the headline numbers straight from the CSVs, outside the suite. They agree.

## 10. How to run / reproduce

From a fresh clone, five steps:

1. Clone and enter the repo: `git clone
   https://github.com/mhkh-stock/mini20-sql-data-lineage-audit-trail` then `cd
   mini20-sql-data-lineage-audit-trail`.
2. Run `pip install -r requirements.txt`. The file holds comments only, because the
   project uses the standard library only. This installs nothing. It confirms the
   environment is ready.
3. Run `python3 src/build_db.py`. It builds `data/processed/lineage.db` from the
   SAMPLE CSVs and prints the 8 table row counts.
4. Run `python3 src/run_queries.py`. It rebuilds the database, runs all ten queries,
   and writes the ten CSVs to `outputs/`.
5. Run `python3 src/checks.py`. It should print 101 PASS lines and finish with "101
   checks, all passing".

After that, any query runs by hand against the built database, for example: `sqlite3
-header -column data/processed/lineage.db < sql/05_load_run_audit.sql`. That needs
the `sqlite3` command-line tool, separate from Python. The five steps need only
Python 3. I verified them on Python 3.12.3 with SQLite 3.45.1. The schema needs
SQLite 3.30 or newer.

## 11. Results

All results are from the SAMPLE data. The gaps were planted by me. The value is that
the queries find them exactly, with no false positives, and the same queries would
find the same shapes in a real warehouse.

### One column has no source

`dim_product.product_name` is the only orphan warehouse column. The display name is
typed in by hand somewhere and no system feeds it. If a product name is wrong in a
report, there is no upstream system to check it against. No report reads
`product_name` yet, so the damage is contained. The fix is one edge: point the
column at the supplier sheet or the website catalogue. Completeness is 96.55%
overall, 28 of 29 columns. `dim_product` scores 80.00%, 4 of 5. Every other
warehouse table scores 100.00%. One added edge takes the warehouse to 100%.

### One table is loaded but never read

`fact_returns` loaded 3 runs and 125 rows, and no report reads it. The returns story
is invisible to the business even though the data exists. The table is also stale,
which fits: nobody notices a late load on a table nobody reads. The honest choices
are to build the returns report or stop loading the table and say so. A table nobody
reads is a missing report or wasted load.

### One audit row is lying

LR-08 loaded `fact_sales` on 2026-11-12: 1,180 rows written, 37 rejected, marked
`success`. Rejected rows are lost data, so the run cannot honestly be called a
success. It is the only lying row in 30 runs. The fix is one loader rule: when
`rows_rejected > 0`, the status is `partial`, never `success`. Query 05 is the test
that proves the loader does it.

The rest of the trail is honest but not clean. LR-06 failed on 2026-11-10 because
the POS export did not arrive, so one day of sales is missing until it is re-sent.
LR-22 failed on 2026-11-15 because the supplier sheet had 18 rows with a negative
`cost_price`; that sheet needs a `cost_price > 0` validation rule before it is
accepted. LR-28 was partial on 2026-11-17: 2 product keys were missing from
`dim_product`, so the monthly totals exclude them and the aggregate is understated
until those products are added.

In total, 27 of 30 runs succeeded, 2 failed, 1 was partial. 18,598 rows loaded, 57
rejected. The 57 are the 37 from the lying run, the 18 bad supplier rows, and the 2
missing product keys. `fact_sales` alone is 16,374 of the loaded rows, about 88% of
the total.

### Two tables are stale, and one is on the line

Against the last run date in the sample, 2026-11-18, two tables have no good load
inside 7 days. `dim_date` last loaded 2026-11-02, 16 days stale. New sale dates are
not in the calendar dimension, and date-based reports read an old calendar.
`fact_returns` last loaded 2026-11-08, 10 days stale. `dim_product` is the watch
item: last good load 2026-11-11, exactly 7 days before the window end. Fresh by the
rule, stale tomorrow if it does not run. Its 2026-11-15 run failed, and the
freshness query correctly ignores that failed run instead of counting it as a load.

### A price change touches five of six reports

Changing `stg_pos_sales.unit_price` affects 4 warehouse columns across two layers:
`fact_sales.unit_price` and `fact_sales.net_revenue` directly, then
`agg_monthly_sales.avg_unit_price` and `total_revenue` through them. Five reports
must be re-tested: Daily Sales Dashboard, Customer Retention Report, Monthly Revenue
Report, Product Margin Report, and Executive KPI Summary. Only Supplier Cost Watch
is untouched, because it reads `dim_product` only.

The supplier change is the opposite shape. Changing `stg_supplier_prices.cost_price`
reaches one warehouse column, `dim_product.supplier_cost`, and two reports: Product
Margin Report and Supplier Cost Watch. The same walk answers both questions. Only
the starting column changes. That is the point: a change request becomes a query,
not a meeting.

### Where the headline KPI comes from

`fact_sales.net_revenue` traces to 4 source columns: `quantity` and
`unit_price` from the POS tills and from website orders, all calculated with
one rule, quantity x unit_price summed over both feeds. No manual adjustment
and no supplier data touches revenue. A finance question about revenue has a
short, exact answer: two systems, two columns each, one formula. Overall, 19
of the 33 edges are pass-through and 14 calculated. The warehouse mostly copies
and renames; the real maths is narrow: three surrogate keys, three date parts,
the revenue formula, and four monthly aggregates. Every calculated edge states
its formula. No column's rule is just "cleaned".

### What to fix first

The findings write-up ends with the order I would use on a real warehouse with these
results. First, fix the lying audit row: a lying success hides lost data, and the
fix is one loader rule. Second, give `product_name` a source: one edge to 100%.
Third, rebuild `dim_date`, 16 days stale. Fourth, decide on `fact_returns`: build
the report or stop the load. Fifth, validate the supplier sheet before load so LR-22
cannot repeat.

## 12. Limitations & honest notes

The limits, stated as plainly as the results:

- **SAMPLE data only.** The shop, systems, people, loads, and numbers are fictional.
  The findings are the story the planted gaps were designed to tell. Nothing here is
  real client work.
- **The database holds metadata, not warehouse data.** There are no sale, product,
  or customer rows in `lineage.db`. The pack models the warehouse and audits its
  loads. It does not run the loads. `load_runs` is a seeded audit table, not a live
  pipeline log.
- **Edges are recorded by hand.** I wrote `lineage_SAMPLE.csv` myself. Nothing
  parses ETL code or SQL to discover edges, so the completeness score measures
  recorded lineage. A real edge that was never recorded would score as an orphan
  here, and a wrongly recorded edge would be trusted. That is true of every
  hand-kept lineage register.
- **Some staging columns feed nothing.** Six of the 22 staging columns have no
  outgoing edge: POS `customer_id`; website `order_id`, `order_date`,
  `customer_email`, `product_sku`; supplier `supplier_sku`. Part of that is honest
  modelling: a source key need not land in the warehouse. Part shows a seam in my
  model. The website feed is unioned into `fact_sales` for quantity and price, yet
  `sale_key` comes only from POS `sale_id`, `product_key` only from the POS SKU, and
  `dim_date` is built only from POS sale dates. A website-only sale line would have
  no key source here. The queries do not flag this, because they audit the warehouse
  side only.
- **Most warehouse columns are unread, one table is flagged.** Reports read 12
  distinct columns of 29. Query 04 flags the one table no report touches. It does
  not flag unread columns inside used tables, like
  `agg_monthly_sales.avg_unit_price` or `dim_product.product_name`. A dead-column
  query is the natural next query. It is not in this pack.
- **The graph walks assume a clean graph.** The recursive queries use `UNION ALL`
  with no cycle protection. The SAMPLE graph is shallow, two levels at most, so this
  is safe here. A cycle in recorded lineage would make the walk loop. Query 02
  groups by column, transform type, and depth, so a column reached at two depths
  would appear twice. Neither case occurs in this data.
- **SQLite flavour.** Recursive CTEs, `julianday` freshness maths, and
  `GROUP_CONCAT` are SQLite-flavoured. The model ports to PostgreSQL with the same
  tables, but the queries need small changes. Query 10 omits the `RECURSIVE`
  keyword, which SQLite allows and PostgreSQL does not. I verified query 10 still
  walks to depth 2 in SQLite.
- **One fixed sample window.** Freshness is measured against the data's own last run
  date, so the query stays honest on new data. The window, 19 October to 18 November
  2026, is fixed, and the 7-day threshold is my choice, written into query 06. A
  real warehouse would set the threshold per table. Here `agg_monthly_sales` loads
  every 7 to 9 days and stays fresh only because its last run is recent.
- **The schema allows some inconsistent states.** Foreign keys prove an
  edge's tables and columns exist, not that the column belongs to the named
  table, that edges point staging-to-warehouse, or that load runs target
  warehouse tables. The loader and checks keep the SAMPLE data consistent.
  Likewise `uses_tables` is never read by code: dependencies come from
  `uses_columns` only, so if the lists disagreed the database would silently
  follow `uses_columns`. In the shipped file they agree for all six reports;
  I checked, but no suite check enforces it.
- **Check-count wording is stale in two files.** The suite runs 101 checks and the
  README says 101. But `data/README.md` and `outputs/lineage_findings.md` still say
  100 checks, and a comment in `src/checks.py` still calls the self-count check
  number 100. The code is right and the suite passes. Those mentions predate the
  last check added. I record the mismatch here rather than quietly rewriting files
  in a documentation pass.
- **The output check compares parsed rows, not bytes.** The suite compares each
  CSV's header and rows to the live query, empty cells standing for NULL. I
  byte-compared regenerated outputs against the shipped ones while writing this
  document and all ten matched. The suite itself proves row equality, which is the
  part that matters for correctness.
- **The findings write-up is hand-written.** Its numbers match the verified
  outputs and the suite pins the numbers it quotes, but no script regenerates
  it. If the SAMPLE data changes, it must be edited by hand or it goes stale.
  The same is true of this document. Owners are also just names in text
  columns: nothing routes a failed load or stale table to its owner. The pack
  finds the problems. It does not alert anyone.

## 13. File structure

```text
mini20-sql-data-lineage-audit-trail/
  README.md
  DOCUMENTATION.md
  LICENSE
  requirements.txt
  .gitignore
  data/
    README.md
    raw/
      systems_SAMPLE.csv
      tables_SAMPLE.csv
      columns_SAMPLE.csv
      lineage_SAMPLE.csv
      load_runs_SAMPLE.csv
      reports_SAMPLE.csv
    processed/
      lineage.db            (built locally, not in the repo)
  sql/
    schema.sql
    01_<slug>.sql ... 10_<slug>.sql  (10 queries, named in section 3)
  src/
    build_db.py
    run_queries.py
    checks.py
  outputs/
    lineage_findings.md
    query_01_<slug>.csv ... query_10_<slug>.csv  (named in section 8)
```

What each part is for: `README.md` is the short front page. `DOCUMENTATION.md`
is this file. `LICENSE` states the terms: public for viewing, use needs my
written permission. `requirements.txt` records standard-library-only.
`.gitignore` excludes the built database, bytecode, and virtual environments.
`data/README.md` is the data dictionary and records the three planted gaps.
`data/raw/` holds the six SAMPLE CSVs. `data/processed/lineage.db` is the built
database, local only, never uploaded. `sql/schema.sql` is the 8-table schema;
`sql/01` to `sql/10` are the ten queries. `src/build_db.py` builds the
database, `src/run_queries.py` writes the output CSVs, `src/checks.py` is the
101-check suite. `outputs/lineage_findings.md` is the findings write-up, and
the `query_01` to `query_10` CSVs are the query results.

I published this pack on GitHub on Friday 20 November 2026, at
https://github.com/mhkh-stock/mini20-sql-data-lineage-audit-trail. The SAMPLE data
is fictional. The questions, the schema, and the SQL patterns are the real work, and
they are the same ones I would use on a real warehouse.
