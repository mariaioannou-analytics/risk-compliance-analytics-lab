
# Financial Crime Case Investigation Analysis

## Project Overview

This project demonstrates how SQL can support financial crime investigations, customer risk analysis and risk-based case prioritisation using four interconnected synthetic datasets.

## Business Objectives

- Identify customers requiring further investigation.
- Analyse high-risk transactions and high-severity alerts.
- Prioritise active investigation cases.
- Compare existing customer risk ratings with an investigation score.
- Validate data integrity across multiple relational tables.

## Dataset

| Dataset | Records |
|---|---:|
| Customers | 50 |
| Transactions | 500 |
| Alerts | 120 |
| Cases | 60 |

All datasets are synthetic and designed for analytical demonstration purposes.

## Tools and SQL Skills

- SQL / DuckDB
- Google Colab
- INNER JOIN and LEFT JOIN
- GROUP BY and HAVING
- Conditional aggregation
- CASE WHEN
- Common Table Expressions (CTEs)
- COALESCE
- Window functions (ROW_NUMBER)
- Multi-table aggregation
- Data reconciliation and validation

## Analytical Workflow

1. Customer Risk Profiling
2. Alert Activity Analysis
3. Transaction Risk Analysis
4. Case Prioritisation
5. Integrated Customer Risk Profile
6. Data Validation
7. Investigation Scoring and Ranking

## Key Findings

- 47 active investigation cases were identified.
- 4 cases were classified as Critical, 11 as High and 32 as Standard.
- Six of the ten highest-ranked customers had an existing Medium risk rating.
- Customer C026 achieved the highest investigation score of 21.
- Customer C047, classified as Medium risk, ranked third with a score of 14.

These findings illustrate how transaction activity, alerts and investigation history can complement existing customer risk classifications.

## Data Quality and Validation

Customer-level pre-aggregation was applied to prevent row multiplication across one-to-many relationships.

All five reconciliation checks matched the original dataset totals.

## Limitations

The investigation score uses illustrative weights and is not a validated AML risk model.

Alerts and investigation cases may contain overlapping risk indicators. The results support investigation prioritisation rather than establish evidence of financial crime.

## How to Run

Open the Jupyter notebook in Google Colab or Jupyter.

Install DuckDB if required, make the four CSV datasets available in the working directory and execute the notebook cells sequentially.
