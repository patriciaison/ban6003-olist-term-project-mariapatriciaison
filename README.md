# BAN 6003 Final Project Option 2: Olist E-Commerce Orders

**BAN 6003: Data Management and Analytics Integration**  
**Final Project GitHub Template**

This repository contains the project starter notebook, curated data files, environment files, and output folders for the Olist E-Commerce final project option.

Detailed project instructions, milestone requirements, due dates, rubric, report guide, and presentation guide are provided in Canvas/LMS.

## Start Here

Open:

```bash
notebooks/olist_project_starter.ipynb
```

The notebook includes starter sections for:

- loading the data
- basic data profiling
- Milestone 1
- Milestone 2
- Milestone 3
- final interpretation, ethics, and recommendations

The starter notebook is not a finished project. Replace placeholders, add your own code, explain your decisions, and build your own final report.

## Data

The curated CSV files are in:

```bash
data/
```

This option uses e-commerce orders, customers, order items, payments, products, sellers, reviews, delivery dates, and geography-related fields. A common final ABT is one row per order.

Important: `order_items.csv`, `order_payments.csv`, and `order_reviews.csv` may have multiple rows per order. Aggregate lower-level tables by `order_id` before merging them into an order-level ABT.

See `data/README.md` for row meaning, expected keys, target eligibility, and join guidance for each file.

## Working Environment

Recommended path:

1. Create your own repository from this template.
2. Open the repository in GitHub Codespaces.
3. Wait for dependencies to install automatically.
4. Open the starter notebook.
5. Run cells from top to bottom.

Local path:

```bash
conda activate base
python -m pip install -r requirements.txt
code .
```

## Expected Repository Organization

Use the existing folders:

- `notebooks/`: your project notebook
- `data/`: provided data files
- `outputs/`: final ABT, data dictionary, model metrics, or exported outputs
- `reports/`: HTML report or other final report files

## Final Submission

Submit your GitHub repository link through Canvas.

Your final repository should include:

- final notebook `.ipynb`
- HTML report exported from the notebook
- final ABT, if required
- data dictionary
- model metrics or structured analysis outputs
- presentation or recording, according to Canvas instructions

If your repository is private, make sure the instructor has access before submitting the link.

## Milestone 2: Data Integration and Preliminary ABT

**Status:** Completed – November 13, 2026

### Project Progress

- Cleaned and standardized the Olist source data.
- Aggregated order items, payments, and reviews before integration.
- Constructed a preliminary ABT with one row per order.
- Validated joins, row counts, duplicate keys, and missingness.
- Independently verified pandas aggregations using DuckDB SQL.
- Documented all variables and established data leakage controls.

### Key Results

| Metric | Result |
|---|---:|
| ABT rows | 25,000 |
| ABT columns | 42 |
| Unique order IDs | 25,000 |
| Duplicate order IDs | 0 |
| Target-eligible orders | 24,222 |
| Late orders | 1,918 |
| Late delivery rate | 7.92% |
| Candidate predictors | 20 |
| Excluded leakage columns | 10 |

### Milestone 2 Deliverables

- [Updated Project Notebook](notebooks/olist_project_starter.ipynb)
- [Preliminary ABT](outputs/olist_preliminary_abt.csv)
- [Data Dictionary](outputs/olist_data_dictionary.csv)

### Reproducibility

Install the required Python packages using:

    pip install -r requirements.txt

Open the project notebook and restart the kernel before running all cells. DuckDB SQL validation requires no external database account or connection string.

### Next Step

Milestone 3 will focus on preparing the modeling dataset, addressing class imbalance, finalizing the late-delivery definition, and developing an initial classification model.