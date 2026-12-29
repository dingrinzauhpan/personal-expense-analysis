# Personal Expense Analysis 💰

## Project Overview

This project analyzes a simulated personal financial transaction dataset using Python and data analysis techniques.

The goal is to examine income, expenses, monthly financial performance, spending categories, and payment methods to identify financial patterns and generate useful insights.

**Important:** This dataset is simulated and does not represent actual personal financial records.

## Project Objectives

- Analyze total income and expenses.
- Calculate net balance and overall savings rate.
- Identify the largest spending categories.
- Compare monthly income and expenses.
- Examine monthly financial performance.
- Analyze payment method usage.
- Create visualizations to communicate financial insights.

## Dataset Overview

The dataset contains 257 simulated financial transactions with 6 columns.

| Column | Description |
|---|---|
| Date | Transaction date |
| Type | Income or Expense |
| Category | Transaction category |
| Description | Transaction description |
| Payment_Method | Payment method used |
| Amount | Transaction amount in MMK |

**Transaction breakdown:**
- Total transactions: 257
- Expense transactions: 240
- Income transactions: 17

## Tools & Technologies

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Key Financial Results

| Metric | Result |
|---|---:|
| Total Income | 5,921,140 MMK |
| Total Expenses | 6,464,132 MMK |
| Net Balance | -542,992 MMK |
| Overall Savings Rate | -9.17% |

## Key Findings

- Expenses exceeded income, resulting in a negative net balance of 542,992 MMK.
- Housing was the largest spending category, accounting for 33.11% of total expenses.
- December recorded the highest monthly expenses.
- July recorded the highest monthly income and the best monthly financial balance.
- Cash had the highest average transaction amount compared with WavePay.

### Financial Interpretation

The negative savings rate indicates that total expenses exceeded total income during the analyzed period.

The results highlight the importance of monitoring major spending categories and comparing monthly income against expenses.

## Visualizations

### 1. Expense Category Distribution

![Expense Category Distribution](visualizations/expense_category_distribution.png)

### 2. Expense Percentage by Category

![Expense Percentage by Category](visualizations/expense_percentage_by_category.png)

### 3. Monthly Expenses

![Monthly Expenses](visualizations/monthly_expenses.png)

### 4. Monthly Income vs Expenses

![Monthly Income vs Expenses](visualizations/monthly_income_vs_expenses.png)

### 5. Monthly Financial Balance

![Monthly Financial Balance](visualizations/monthly_financial_balance.png)

### 6. Monthly Savings Rate

![Monthly Savings Rate](visualizations/monthly_savings_rate.png)

### 7. Payment Method Analysis

![Payment Method Analysis](visualizations/payment_method_analysis.png)

## Project Structure

```text
Project02_Personal_Expense_Analysis/
├── data/
│   └── personal_expenses.csv
├── notebooks/
│   └── personal_expense_analysis.ipynb
├── reports/
│   └── personal_expense_analysis_report.md
├── visualizations/
│   ├── expense_category_distribution.png
│   ├── expense_percentage_by_category.png
│   ├── monthly_expenses.png
│   ├── monthly_financial_balance.png
│   ├── monthly_income_vs_expenses.png
│   ├── monthly_savings_rate.png
│   └── payment_method_analysis.png
├── requirements.txt
└── README.md
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/dingrinzauhpan/personal-expense-analysis.git
cd personal-expense-analysis
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Open the analysis notebook

Open:

`notebooks/personal_expense_analysis.ipynb`

Run the notebook cells to explore the analysis.

## Skills Demonstrated

- Data loading and inspection
- Data quality checks
- Data filtering and grouping
- Aggregation and financial calculations
- Exploratory Data Analysis (EDA)
- Data visualization
- Financial performance analysis
- Communicating analytical findings

## Limitations

- The dataset is simulated and does not represent real financial behavior.
- The analysis is based on a limited set of transaction records.
- Findings should be interpreted as results from this dataset, not general financial conclusions.

## Conclusion

This project demonstrates practical data analysis skills using Python, including data inspection, grouping, aggregation, financial calculations, visualization, and reporting.

It also demonstrates how data analysis can help identify spending patterns and understand financial performance.

## Author

Data Analysis Portfolio Project – Project 02