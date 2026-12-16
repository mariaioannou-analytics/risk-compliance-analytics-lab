# Financial Crime Case Investigation Analysis

SQL / DuckDB case study using four linked synthetic datasets to prioritise investigations and identify customers for further review.

## Run the notebook
Install Python and DuckDB (`pip install duckdb`), then open `Financial_Crime_Case_Investigation_cleaned.ipynb` in Jupyter or Colab. The notebook reads CSV files from `data/` or the current directory. Run all cells in order. Retained outputs show the original Colab run; the unified queue is an additional query derived from the original ranking.

## Data and methods
- 50 customers, 500 transactions, 120 alerts, 60 cases.
- SQL joins, GROUP BY, conditional aggregation, CTEs, COALESCE, reconciliation and ROW_NUMBER window functions.
- Pre-aggregation avoids fan-out across customer-level joins; case-to-alert joins use linked alert IDs.

## Key findings
- 47 active cases: 4 Critical, 11 High and 32 Standard.
- C026 ranks first (21), C025 second (19), and Medium-risk C047 third (14).
- Six of the top ten customers have a Medium existing risk rating.
- Reconciliation matched all five baseline totals (50 / 500 / 120 / 60 / 47).

## Limitations
All records and country risk classifications are synthetic. Scoring weights are illustrative, related alerts and cases may overlap, and there are no validated outcome labels. Scores prioritise review; they do not prove financial crime or replace formal AML risk assessment.


