<div align="center">

# Customer Behaviour Analysis

**Retail customer analytics using Python, PostgreSQL and Power BI**

A practical end-to-end analytics project exploring purchasing patterns,
customer segments, product performance, discounts, subscriptions and
fulfilment preferences.

[![Python](https://img.shields.io/badge/Python-3.14%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Power
BI](https://img.shields.io/badge/BI-Power%20BI-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Pandas](https://img.shields.io/badge/Data-Pandas-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Environment](https://img.shields.io/badge/Environment-uv-DE5FE9)](https://docs.astral.sh/uv/)

</div>

------------------------------------------------------------------------

## Project Overview

This project analyses a retail customer-shopping dataset to understand
how customers purchase products and how demographic, behavioural,
promotional and fulfilment attributes relate to purchasing activity.

The workflow combines:

- **Python and Pandas** for data inspection, cleaning, feature
  engineering and preparation.
- **PostgreSQL** for structured business analysis using aggregations,
  subqueries, common table expressions and window functions.
- **Power BI** for an interactive dashboard intended to make customer
  and sales patterns easier to explore.

The repository includes the source dataset, Jupyter notebook, SQL
analysis, Power BI report and a dashboard screenshot.

## Business Objectives

The analysis is organised around the following questions:

1.  How does purchase revenue differ by gender and age group?
2.  Which products receive the strongest average customer ratings?
3.  How do average purchase amounts compare across shipping methods?
4.  Do subscribers and non-subscribers differ in customer count, average
    spend and total revenue?
5.  Which products have the highest share of discounted purchases?
6.  How can customers be grouped using their previous-purchase history?
7.  Which products are most frequently purchased within each category?
8.  How do repeat-purchase behaviour and subscription status intersect?

These questions support practical discussions around merchandising,
customer retention, promotion design and fulfilment strategy.

## Technology Stack

| Tool             | Role                                      |
|------------------|-------------------------------------------|
| Python           | Data preparation and analysis             |
| Pandas           | Data manipulation and feature engineering |
| Jupyter Notebook | Exploratory and reproducible analysis     |
| PostgreSQL       | Relational querying and business analysis |
| SQLAlchemy       | Python-to-database connectivity           |
| psycopg2-binary  | PostgreSQL driver                         |
| python-dotenv    | Local environment-variable management     |
| Power BI Desktop | Dashboard development                     |
| uv               | Python project and dependency management  |

## Dataset

**File:** `customer_shopping_behavior.csv`

The checked-in dataset contains **3,900 records and 18 original
columns**. It describes retail shopping activity and includes:

- Customer attributes: customer ID, age and gender
- Product attributes: item, category, size, colour and season
- Transaction attributes: purchase amount and payment method
- Customer behaviour: previous purchases and purchase frequency
- Experience and fulfilment: review rating and shipping type
- Promotion and loyalty: discount usage and subscription status
- Geography: customer location

The notebook’s initial data inspection reports 37 missing values in
`Review Rating`; the other 17 columns are complete in that inspected
version. Treat the dataset as a sample for analytical demonstration, not
as a live production transaction feed.

## Repository Structure

``` text
Customer_Behaviour_Analysis/
├── Customer_Behaviour_Analysis.ipynb
├── Customer Behavior Analysis.sql
├── Customer Behavior Dashboard.pbix
├── Customer Behavior Dashboard SC.png
├── customer_shopping_behavior.csv
├── pyproject.toml
├── uv.lock
├── .python-version
├── .gitignore
└── README.md
```

## Analytical Workflow

### 1. Data inspection and preparation

The notebook loads the CSV into Pandas and inspects its structure, data
types, descriptive statistics and missing values. It then standardises
column names for easier downstream use and creates additional analytical
features.

The documented preparation includes:

- Renaming columns into consistent snake_case identifiers.
- Creating an `age_group` field to support age-based comparisons.
- Mapping purchase-frequency labels to approximate day intervals in
  `purchase_frequency_days`.
- Checking the relationship between `discount_applied` and
  `promo_code_used`.
- Removing `promo_code_used` after the notebook confirms that the two
  fields match across the inspected rows.

**Data-quality note:** the notebook identifies missing review ratings.
Any production use should make the missing-value treatment explicit and
preserve the distinction between an absent rating and a low rating.

### 2. PostgreSQL analysis

The SQL script contains ten business-oriented queries. Techniques
demonstrated include:

- `GROUP BY` and aggregate functions for revenue and average-spend
  comparisons
- Scalar subqueries for comparison against overall average purchase
  amount
- Conditional aggregation for discount-rate calculations
- Common table expressions (CTEs) for intermediate analytical steps
- `ROW_NUMBER()` with `PARTITION BY` for category-level product ranking
- `CASE` expressions for rule-based customer segmentation

The SQL script expects a PostgreSQL table named `customer` with the
transformed column names used in the queries. The repository does not
currently include a database migration or automated table-creation
script; create and populate the table before running the SQL file.

### 3. Power BI dashboard

The repository contains `Customer Behavior Dashboard.pbix` and
`Customer Behavior Dashboard SC.png`. Open the PBIX file in Power BI
Desktop to inspect the report and interact with its available visuals
and filters.

<figure>
<img src="Customer%20Behavior%20Dashboard%20SC.png"
alt="Customer Behavior Dashboard" />
<figcaption aria-hidden="true">Customer Behavior Dashboard</figcaption>
</figure>

## Setup and Reproduction

### Prerequisites

- Git
- Python version compatible with `.python-version` and `pyproject.toml`
  (the project metadata currently specifies Python `>=3.14`)
- [uv](https://docs.astral.sh/uv/)
- PostgreSQL
- Power BI Desktop (for the `.pbix` report)

### 1. Clone the repository

``` bash
git clone https://github.com/ArnabBiswas0515/Customer_Behaviour_Analysis.git
cd Customer_Behaviour_Analysis
```

### 2. Create the Python environment

``` bash
uv sync
```

Activate the environment if desired:

``` bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

### 3. Run the notebook

Start Jupyter through the managed environment:

``` bash
uv run jupyter notebook
```

Open `Customer_Behaviour_Analysis.ipynb` and execute the cells in order.
In VS Code, open the notebook and select the project `.venv`
interpreter/kernel.

### 4. Configure PostgreSQL

Create a database and load the prepared data into a table named
`customer`. Ensure the table columns match the snake_case names
referenced in `Customer Behavior Analysis.sql`.

For local development, keep credentials outside source control. A `.env`
file can contain:

``` dotenv
DB_HOST=localhost
DB_PORT=5432
DB_NAME=your_database
DB_USER=your_username
DB_PASSWORD="your_password"
```

Add `.env` to `.gitignore`. Do not commit real credentials. When using
SQLAlchemy URLs, URL-encode special characters in credentials or
construct the connection URL with SQLAlchemy’s `URL.create()`.

Install or verify the required packages through `uv sync`; the project
metadata includes Pandas, SQLAlchemy, psycopg2-binary, python-dotenv and
ipykernel as development dependencies.

### 5. Run the SQL analysis

Connect to the configured PostgreSQL database, confirm that the
`customer` table exists, and execute `Customer Behavior Analysis.sql` in
a PostgreSQL client such as pgAdmin or through your preferred SQL
workflow.

### 6. Open the dashboard

Open `Customer Behavior Dashboard.pbix` in Power BI Desktop. If the
report uses a local data source, update its connection settings to point
to your own environment.

## SQL Analysis Catalogue

|  \# | Business question                                                      | SQL concepts            |
|----:|------------------------------------------------------------------------|-------------------------|
|   1 | Revenue by gender                                                      | `SUM`, `GROUP BY`       |
|   2 | Discount users spending at or above the overall average                | Subquery, filtering     |
|   3 | Top five products by average review rating                             | `AVG`, sorting, `LIMIT` |
|   4 | Average purchase amount by Standard vs Express shipping                | Filtering, aggregation  |
|   5 | Subscriber vs non-subscriber customer count, average spend and revenue | Multiple aggregates     |
|   6 | Products with the highest discounted-purchase rate                     | Conditional aggregation |
|   7 | New, Returning and Loyal customer counts                               | CTE, `CASE`             |
|   8 | Top three products within each category                                | CTE, window function    |
|   9 | Subscription status among repeat buyers                                | Filtering, grouping     |
|  10 | Revenue by age group                                                   | Aggregation, sorting    |

## Interpretation and Use

The analysis is designed to help stakeholders investigate:

- **Customer retention:** differences between subscription groups and
  repeat-purchase cohorts.
- **Merchandising:** product/category popularity and customer ratings.
- **Promotion effectiveness:** where discounts are most frequently
  applied and whether discount users still make relatively high-value
  purchases.
- **Fulfilment:** purchase-value comparisons across shipping methods.
- **Customer mix:** revenue distribution across gender and age cohorts.

The SQL queries calculate descriptive comparisons. They do not, by
themselves, establish causality. For example, a higher average purchase
amount for one shipping method would not prove that the shipping method
caused higher spending.

## Known Limitations and Validation Notes

- The dataset is a static sample and does not provide a transaction
  timestamp suitable for time-series or cohort-retention analysis.
- `Customer ID` appears as a row-level identifier in the supplied data;
  validate uniqueness and the business meaning of a customer before
  interpreting row counts as distinct people.
- The notebook reports 37 missing review ratings. The missing-value
  policy should be documented before modelling or KPI publication.
- The SQL segmentation assigns `previous_purchases = 1` to `New`, values
  2–10 to `Returning`, and all remaining values to `Loyal`. Because the
  final `ELSE` also captures zero, validate or revise the rule if
  zero-purchase customers are possible.
- The SQL script assumes the transformed PostgreSQL schema and a table
  named `customer`; it is not a standalone database setup script.
- The notebook checks that discount and promo-code indicators match in
  the dataset before dropping the promo-code field. Recheck this
  assumption if the source data changes.
- The repository should be treated as an analytical portfolio project
  rather than a production-grade data pipeline.

## Future Enhancements

- Add a repeatable database-loading script and schema definition.
- Add automated data-quality checks for nulls, duplicates, allowed
  categories and numeric ranges.
- Separate customer, product and transaction entities if the project
  evolves into a production data model.
- Add time-aware data to enable monthly trends, retention cohorts and
  customer lifetime value analysis.
- Add unit tests for feature engineering and SQL business rules.
- Document dashboard KPIs, filter behaviour and data-refresh steps.
- Add a reproducible export of key query results to support report
  validation.

## Project Deliverables

- Python exploratory analysis: `Customer_Behaviour_Analysis.ipynb`
- SQL business analysis: `Customer Behavior Analysis.sql`
- Power BI dashboard: `Customer Behavior Dashboard.pbix`
- Dashboard screenshot: `Customer Behavior Dashboard SC.png`
- Dataset: `customer_shopping_behavior.csv`

## Author

**Arnab Biswas**

- GitHub: [@ArnabBiswas0515](https://github.com/ArnabBiswas0515)
- Repository:
  [Customer_Behaviour_Analysis](https://github.com/ArnabBiswas0515/Customer_Behaviour_Analysis)

------------------------------------------------------------------------

