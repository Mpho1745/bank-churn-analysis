# Bank Customer Churn Analysis (Excel)

An end-to-end Excel project: cleaning a raw customer dataset, engineering analysis columns with formulas, summarising it with PivotTables, and presenting the results in an interactive dashboard.

![Dashboard](images/dashboard.png)

## Project Goal

Find out **which customers are most likely to leave the bank** (churn) and what they have in common.

## Dataset

- **Source:** [Maven Analytics, Bank Customer Churn](https://mavenanalytics.io/data-playground/bank-customer-churn)
- **Size:** 10,000 customers, 13 original columns
- **Target column:** `Exited` (1 = customer left the bank, 0 = customer stayed)
- A full description of every column is in [`docs/data_dictionary.md`](docs/data_dictionary.md)

## Tools and Skills Used

- Microsoft Excel
- Excel Tables (structured references)
- Formulas: `IF` (nested), `COUNTIF`, `AVERAGE`, `AVERAGEIF`, `ROWS`, `COUNTBLANK`, `SUMPRODUCT`, `LEN`, `TRIM`, `MIN`, `MAX`
- PivotTables and PivotCharts
- Slicers
- Data cleaning and data quality checks

## Repository Structure

```
bank-churn-analysis/
├── README.md
├── data/
│   ├── raw/
│   │   └── Bank_Churn.csv            (original download, never edited)
│   └── Bank_Churn_Cleaned.xlsx       (cleaned workbook with analysis)
├── docs/
│   └── data_dictionary.md
└── images/
    └── dashboard.png
```

## Workbook Contents

| Sheet | What it contains |
|---|---|
| `Data` | The cleaned dataset as an Excel Table (`tblChurn`), including six helper columns |
| `Cleaning_log` | Every cleaning step: the issue, the action, the reason and the rows affected |
| `Formulas` | Each formula used, explained in plain English, and why |
| `Pivots` | Analysis pivots and the churn-rate pivots that feed the charts |
| `Dashboards` | KPI cards, four charts and three slicers |
| `Dashboard_Notes` | How the dashboard works and the key findings |

## Process

### 1. Data cleaning
The raw data was in good condition. Checks found no blanks, no duplicate customers and no stray spaces. The real issues were:
- Two empty columns left over from the CSV conversion (deleted)
- `Balance` and `EstimatedSalary` stored as text because the file uses a dot as decimal separator, while the local Excel expects a comma (converted to numbers)
- Missing number formats, no frozen header and no Excel Table (all applied)

Several unusual values were **reviewed and kept**, because they are plausible for a bank: 59 customers with salary under 1,000, 15 customers aged 80 or over, and 3,617 customers (36%) with a zero balance. Two surname issues were recorded but left unchanged: "MacDonald" and "Macdonald" both appear, and 92 surnames contain a `?` where special characters were lost in the original file.

The full list is in the `Cleaning_log` sheet.

### 2. Helper columns (formulas)
Six columns were added with `IF` formulas so that raw values become readable groups:

| Column | Purpose |
|---|---|
| Churn Status | Churned or Retained (instead of 1/0) |
| Active Status | Active or Inactive (instead of 1/0) |
| Age Group | 18-29, 30-39, 40-49, 50-59, 60+ |
| Credit Score Band | Poor, Fair, Good, Very Good, Excellent |
| Balance Category | Zero Balance, Low, Medium, High |
| Tenure Group | New, Established, Loyal |

Each formula and the reasoning behind it is in the `Formulas` sheet.

### 3. Analysis and dashboard
Because `Exited` is 1 or 0, its **average is the churn rate**. This was used in every pivot. The dashboard shows four KPI cards and four churn-rate charts (country, gender, age group, number of products), with slicers for Active Status, Gender and Geography.

## Key Findings

- **Overall churn is 20.4%** (2,037 of 10,000 customers).
- **Germany has the highest churn at 32.4%**, about double France (16.2%) and Spain (16.7%).
- **Female customers churn more than male customers** (25.1% against 16.5%).
- **Churn peaks at ages 50 to 59 (56.0%)** and falls to 27.9% for customers aged 60 and over.
- **Customers with 2 products churn least (7.6%).** Customers with 1 product churn at 27.7%. Customers with 3 products churn at 82.7% and all 60 customers with 4 products churned, but these groups are small (326 customers combined), so those rates are less reliable.

## Limitations

- The KPI cards show the full dataset and do not respond to the slicers.
- This is a descriptive analysis. It shows which groups churn more, not why.
- The dataset does not state a currency, so balances and salaries are unitless.
- Slicers and PivotCharts need desktop Excel to work fully.

## How to Use

1. Download `data/Bank_Churn_Cleaned.xlsx`.
2. Open it in Excel.
3. Go to the `Dashboards` sheet and click the slicers to filter the charts. Use the funnel icon with the red X to clear a filter.

## Author

Mphokuhle Mguni · [LinkedIn](https://www.linkedin.com/in/mphokuhle-mguni-a1a4692b4)
