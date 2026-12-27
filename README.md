
# PayNest – Merchant Health & Payment Performance Analysis

## Project Overview

PayNest is a UPI payment aggregator facing challenges related to payment failures, merchant retention and settlement discrepancies.This capstone project analyses over 40,000 UPI transaction records to identify payment failure patterns, evaluate merchant performance, review settlement gaps and measure GMV against business targets.The project covers the complete data analytics lifecycle, from database creation and data extraction to data cleaning, reporting, visualisation and business recommendations.

## Business Objectives

- Identify the major reasons behind payment failures.
- Analyse transaction performance across banks, cities and payment modes.
- Evaluate merchant performance and identify high-risk merchants.
- Identify settlement discrepancies.
- Compare actual GMV against category-wise targets.
- Estimate the financial impact of reducing payment failures.
- Provide practical recommendations to improve merchant performance.

## Tools and Technologies

## Tools And Applications
Google BigQuery | Database creation and management
SQL | Data extraction and analysis
Python | Data cleaning and transformation
Pandas and NumPy | Data manipulation and aggregation
Microsoft Excel | MIS reporting and reconciliation
Power BI | Interactive dashboards and reporting
DAX | KPI calculations and business measures
Microsoft Word | Business decision memo

## Dataset Description

The dataset contains five tables covering payment activities from January to December 2025.

| Dataset | Description |
| Transactions | UPI payment attempts, amounts, status and failure reasons |
| Merchants | Merchant details, city, category and KYC status |
| Settlements | Monthly merchant settlement records |
| Fee Rates | MDR percentages for different payment modes |
| Category Targets | Monthly GMV targets for merchant categories |

## Project Workflow

BigQuery → SQL → Python → Excel → Power BI → Business Recommendations

### Stage 1: Database Management

- Created a database and imported five datasets into Google BigQuery.
- Implemented date-based partitioning and merchant ID clustering.
- Verified table schemas, data types and record counts.

### Stage 2: SQL Analysis

- Extracted transaction and settlement data using SQL.
- Used joins, CTEs, aggregations and window functions.
- Applied ROW_NUMBER() to identify duplicate transactions.
- Used RANK() to compare payment failure rates.
- Used LAG() to calculate month-on-month changes in failed transaction amounts.
- Identified merchant-month records performing below their category average.

### Stage 3: Python Data Cleaning

- Performed exploratory data analysis using Pandas and NumPy.
- Identified missing values, duplicate records and inconsistent text values.
- Standardised merchant details, transaction status and payment information.
- Removed invalid transactions and test merchant records.
- Maintained a change log to document cleaning operations.
- Created merchant-month and failure summary datasets.
- Calculated financial metrics and settlement gaps.

### Stage 4: Excel MIS Reporting

- Developed a formula-driven management reporting workbook.
- Created city-wise and category-wise performance summaries.
- Used SUMIFS, IFERROR, INDEX, MATCH and LARGE functions.
- Created an interactive city selection dashboard using Data Validation.
- Identified the top 10 merchants by failed transaction amount.
- Used Pivot Tables, slicers and conditional formatting.
- Reconciled Excel results with Python calculations.

### Stage 5: Power BI Dashboard

Developed a three-page interactive report to monitor business performance.

#### Page 1: Business Overview

- Gross Merchandise Value (GMV)
- Transaction success rate
- Failed transaction amount
- Fee income
- Monthly GMV versus target
- City-wise merchant performance

#### Page 2: Failure Analysis

- Bank-wise failure rates
- Payment mode performance
- Failure reason distribution
- Merchants with high failed transaction amounts
- What-if analysis for reducing payment failures

#### Page 3: Merchant Risk

- Merchant-level performance
- Settlement gap analysis
- High-risk merchant identification
- GMV versus transaction success rate
- Conditional formatting for settlement discrepancies

Additional Power BI concepts used:

- Star schema data modelling
- One-to-many relationships
- DAX measures
- What-if parameters
- Row-Level Security (RLS)

### Stage 6: Business Decision and Reconciliation

- Compared control totals across SQL, Python, Excel and Power BI.
- Documented differences between raw and cleaned data.
- Prepared an assumptions log to explain analytical decisions.
- Evaluated alternative business definitions and their financial impact.
- Prepared a management memo containing findings, recommendations and limitations.

## Key Performance Indicators

| KPI | Calculation |
| GMV | Total value of successful transactions |
| Success Rate | Successful transactions / Total attempts |
| Failure Rate | Failed transactions / Total attempts |
| Failed Amount | Total value of failed transactions |
| Fee Income | Successful transaction amount × MDR / 100 |
| Settlement Gap | GMV - Fee Income - Settled Amount |
| Target Attainment | Actual GMV / Target GMV |

## Key Business Insights

- Payment failure rates help identify areas requiring technical investigation.
- Failed transaction amounts represent potential business value that could be recovered through improved payment reliability.
- Settlement discrepancies require further reconciliation by the finance team.
- Merchant-level analysis helps identify businesses requiring additional support.
- Category-wise target analysis helps evaluate business performance against planned objectives.

## Business Recommendations

- Investigate banks and payment modes with higher failure rates.
- Prioritise merchants with high failed transaction amounts and low success rates.
- Review settlement discrepancies and resolve confirmed payment issues.
- Improve merchant support in Pune.
- Monitor transaction performance and financial KPIs regularly.

## Project Structure

```text
PayNest-End-to-End-Payment-Analytics/
│
├── 1_BigQuery/
│   ├── tables_screenshot.png
│   ├── row_counts_screenshot.png
│   └── design_note.txt
│
├── 2_SQL/
│   ├── extract_txn.csv
│   ├── extract_settle.csv
│   ├── queries.sql
│   └── query_answers.txt
│
├── 3_Python/
│   ├── clean_pipeline.ipynb
│   ├── change_log.csv
│   ├── cleaned_txn.csv
│   ├── merchants_clean.csv
│   ├── merchant_month.csv
│   └── failure_summary.csv
│
├── 4_Excel/
│   └── PayNest_MIS.xlsx
│
├── 5_PowerBI/
│   ├── PayNest.pbix
│   └── report_pages.pdf
│
├── 6_Decision/
│   ├── control_totals.xlsx
│   ├── assumptions_log.xlsx
│   └── memo_to_Neha.docx
│
└── README.md
```

## Project Limitations

- The dataset does not contain direct information about merchant churn or reasons for leaving PayNest.
- GMV targets are available at the category level, not the city level.
- Missing settlement records require further investigation before confirming payment discrepancies.
- What-if analysis provides estimated financial improvements rather than guaranteed outcomes.

## Skills Demonstrated

- SQL and Database Management
- Exploratory Data Analysis
- Data Cleaning and Transformation
- ETL Pipeline
- Data Quality Management
- Financial Reconciliation
- Advanced Excel and MIS Reporting
- Power BI and DAX
- Data Modelling
- Business Intelligence
- Business Problem Solving
- Data Storytelling

## Conclusion

This project demonstrates how raw transactional data can be converted into meaningful business insights using multiple analytical tools.
By combining SQL, Python, Excel and Power BI, the project provides a structured approach to identifying payment failures, evaluating merchant performance, reviewing settlement risks and supporting business decisions.

## Author

**Yaman Sethi**

Aspiring Data Analyst

- LinkedIn: https://www.linkedin.com/in/yamansethi19
- GitHub: https://github.com/Yaman-sethi
**
