# Personal Expense Analysis

## 1. Project Overview

This project analyzes a simulated personal financial transaction dataset using Python. The goal is to understand income, expenses, monthly financial performance, spending categories, and payment methods.

**Note:** This project uses simulated data, not actual personal financial records.

## 2. Project Objectives

- Analyze total income and expenses.
- Calculate net balance and savings rate.
- Identify the largest spending categories.
- Compare monthly income and expenses.
- Analyze payment method usage.
- Discover useful financial insights from the data.

## 3. Tools and Technologies

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## 4. Dataset Overview

The dataset contains 257 transactions and 6 original columns:

- Date
- Type
- Category
- Description
- Payment_Method
- Amount

The dataset contains:
- 240 expense transactions
- 17 income transactions

Data quality checks found no missing values or duplicate rows.

## 5. Financial Overview

| Metric | Amount |
|---|---:|
| Total Income | 5,921,140 MMK |
| Total Expenses | 6,464,132 MMK |
| Net Balance | -542,992 MMK |
| Savings Rate | -9.17% |

Total expenses exceeded total income by 542,992 MMK. The negative savings rate indicates an overall financial deficit.

## 6. Expense Category Analysis

Housing was the largest expense category, accounting for 33.11% of total expenses.

| Category | Percentage |
|---|---:|
| Housing | 33.11% |
| Shopping | 22.75% |
| Education | 13.12% |
| Health | 9.63% |
| Entertainment | 7.55% |
| Utilities | 7.01% |
| Food | 3.71% |
| Transport | 3.11% |

Housing, Shopping, and Education were the three largest spending categories. Transport had the lowest total expenditure.

**Insight:** Housing is the first category worth investigating for potential cost reductions.

## 7. Monthly Financial Analysis

- December recorded the highest expenses at 732,917 MMK.
- January recorded the lowest expenses at 400,726 MMK.
- July had the highest income at 634,066 MMK.
- July achieved the best monthly balance at +170,829 MMK.
- December had the worst monthly balance at -218,864 MMK.
- Only three months had positive balances: January, May, and July.

July recorded the highest savings rate at 26.94%, while December recorded the lowest at -42.58%.

**Insight:** Monthly financial performance varied considerably. December's spending was particularly high relative to income.

## 8. Payment Method Analysis

| Payment Method | Transactions | Total Expenses (MMK) | Average (MMK) |
|---|---:|---:|---:|
| Cash | 83 | 2,433,472 | 29,318.94 |
| WavePay | 86 | 2,410,934 | 28,034.12 |
| KBZPay | 71 | 1,619,726 | 22,813.04 |

Key findings:

- Cash had the highest total expenditure.
- WavePay had the highest transaction count.
- KBZPay had the lowest total expenditure.
- Cash transactions averaged approximately 1,284.82 MMK more than WavePay transactions.

**Insight:** Although WavePay was used for more transactions, Cash accounted for slightly more total spending.

## 9. Recommendations

1. Review Housing expenses to identify possible savings.
2. Monitor Shopping expenses because they represent the second-largest spending category.
3. Set monthly spending limits based on income.
4. Review months with negative balances to identify spending patterns.
5. Track payment methods to better understand transaction behavior.

## 10. Limitations

- The dataset is simulated and may not represent real financial behavior.
- The analysis covers only one year.
- The results describe patterns in this dataset and should not be treated as predictions.

## 11. Conclusion

This project demonstrates how Python and data analysis libraries can be used to examine financial transactions and identify spending patterns.

The analysis found that total expenses exceeded total income, resulting in a negative overall balance. Housing was the largest expense category, while July had the strongest monthly financial performance.

The project provided practical experience in data cleaning, grouping, aggregation, financial calculations, visualization, and analytical reporting.