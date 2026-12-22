# Data Dictionary

The workbook table is called `tblChurn` and holds 10,000 rows (one per customer).

## Original columns (from the raw CSV)

| Column | Type | Description | Values / Range |
|---|---|---|---|
| CustomerId | Number (ID) | Unique identifier for each customer. Not a quantity, so it has no thousands separator. | Unique per row |
| Surname | Text | Customer's surname. 92 values contain a `?` where special characters were lost in the original file. | Free text |
| CreditScore | Number | Customer's credit score | 350 to 850 |
| Geography | Text | Country of the customer | France, Germany, Spain |
| Gender | Text | Customer's gender | Female, Male |
| Age | Number | Customer's age in years | 18 to 92 |
| Tenure | Number | Number of years the customer has been with the bank | 0 to 10 |
| Balance | Number | Account balance. 3,617 customers have a balance of 0. | 0 and above |
| NumOfProducts | Number | Number of bank products the customer holds | 1 to 4 |
| HasCrCard | Number (flag) | Whether the customer has a credit card | 1 = yes, 0 = no |
| IsActiveMember | Number (flag) | Whether the customer is an active member | 1 = yes, 0 = no |
| EstimatedSalary | Number | Estimated annual salary | Positive values |
| Exited | Number (flag) | Whether the customer left the bank. **This is the target column.** | 1 = churned, 0 = stayed |

## Added columns (formulas)

| Column | Based on | Logic | Values |
|---|---|---|---|
| Churn Status | Exited | 1 is Churned, otherwise Retained | Churned, Retained |
| Active Status | IsActiveMember | 1 is Active, otherwise Inactive | Active, Inactive |
| Age Group | Age | Under 30, under 40, under 50, under 60, otherwise 60+ | 18-29, 30-39, 40-49, 50-59, 60+ |
| Credit Score Band | CreditScore | Below 580, below 670, below 740, below 800, otherwise Excellent | Poor, Fair, Good, Very Good, Excellent |
| Balance Category | Balance | 0, below 100,000, below 150,000, otherwise High | Zero Balance, Low (under 100k), Medium (100k-150k), High (150k+) |
| Tenure Group | Tenure | 2 or less, 6 or less, otherwise Loyal | New (0-2 yrs), Established (3-6 yrs), Loyal (7-10 yrs) |

## Key calculations

| Measure | Formula | Notes |
|---|---|---|
| Total customers | `=ROWS(tblChurn[])` | 10,000 |
| Customers churned | `=COUNTIF(tblChurn[Churn Status],"Churned")` | 2,037 |
| Churn rate | `=AVERAGE(tblChurn[Exited])` | 20.4%. Works because Exited is 1 or 0. |
| Average balance (excl. zero) | `=AVERAGEIF(tblChurn[Balance],">0")` | Excludes the 3,617 zero-balance customers |
