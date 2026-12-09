# Predicting Late Deliveries in Olist E-Commerce

**BAN 6003: Data Management and Analytics Integration**

**Final Project, Option 2: Olist E-Commerce Orders**

**Maria Patricia Ison, Fall 2026**

This repository contains the final project for BAN 6003: an end-to-end data management and analytics workflow that integrates nine Olist source tables into an order-level analytic base table, then uses it to predict whether an order will be delivered after its promised date.

The prediction point is fixed at order approval, so only information available at that moment is used as a predictor. Ten columns that would otherwise be informative are excluded because their values are only known after the delivery outcome.

## Key Results

| Metric | Result |
|---|---:|
| Source tables integrated | 9 |
| Final ABT | 25,000 rows x 42 columns |
| Unique order IDs | 25,000 |
| Duplicate order IDs | 0 |
| Orders with a defined target | 24,222 |
| Orders excluded as out of scope | 778 |
| Late orders | 1,592 |
| Late delivery rate | 6.57% |
| Candidate predictors | 20 |
| Excluded for data leakage | 10 |
| Baseline accuracy (always on time) | 93.43% |
| Baseline recall | 0.0% |
| Balanced logistic regression accuracy | 69.42% |
| Balanced logistic regression recall | 63.6% |
| Balanced logistic regression precision | 12.9% |
| ROC AUC | 0.732 |

Accuracy is not the headline. Because only 6.57% of orders are late, predicting "on time" for every order is already 93.43% accurate while catching no late deliveries at all. The class-weighted model trades accuracy for recall, catching 253 of 398 late orders in the test set at the cost of 1,707 false alarms. The report explains why that trade is the right one to evaluate and what it would cost operationally.

## Report Structure

The full report is the notebook, organized into the required sections:

1. Executive Summary
2. Business Problem and Analytical Question
3. Data Sources and Raw Data Description
4. Data Profiling Summary
5. Cleaning and Transformation Summary
6. Integration, Database, SQL and ABT Construction
7. Data Dictionary and Final ABT Checks
8. Modeling or Analytical Method
9. Results and Business Interpretation
10. Limitations, Ethics and Responsible Use
11. Business Recommendations

An AI Use Disclosure appears at the end.

## Deliverables

- [Final project notebook](notebooks/olist_project_starter.ipynb)
- [Final ABT](outputs/olist_final_abt.csv), 25,000 rows x 42 columns
- [Data dictionary](outputs/olist_data_dictionary.csv), 42 rows x 8 fields
- [Model comparison metrics](outputs/olist_model_results_milestone3.csv)

## Repository Organization

- `notebooks/`: the project notebook, which is the full report
- `data/`: the provided Olist source CSV files
- `outputs/`: final ABT, data dictionary, and model metrics
- `reports/`: exported report files

## Reproducing This Analysis

1. Open the repository in GitHub Codespaces, or clone it locally.
2. Install dependencies:

       pip install -r requirements.txt

3. Open `notebooks/olist_project_starter.ipynb`.
4. Restart the kernel and run all cells from top to bottom.

The notebook runs end to end with no external database account or connection string. SQL validation uses DuckDB directly against the project CSV files, so no credentials are required and nothing needs to be configured before running.

Running the notebook regenerates `outputs/olist_final_abt.csv` and `outputs/olist_data_dictionary.csv`.

## Data

The curated CSV files are in `data/`. This option uses e-commerce orders, customers, order items, payments, products, sellers, reviews, delivery dates, and geography fields.

`order_items.csv`, `order_payments.csv`, and `order_reviews.csv` contain multiple rows per order. Each was aggregated by `order_id` before being merged, so the final ABT holds exactly one row per order. See `data/README.md` for row meaning, keys, and join guidance for each file.