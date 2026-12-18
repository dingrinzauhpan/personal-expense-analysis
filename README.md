# Personal Expense Analysis

## Project Overview

This project analyzes a simulated personal financial transaction dataset using Python. It explores income, expenses, monthly financial performance, spending categories, and payment methods to identify useful financial insights.

**Note:** The dataset is simulated and does not contain actual personal financial records.

## Objectives

- Analyze total income and expenses.
- Calculate net balance and savings rate.
- Identify the largest spending categories.
- Compare monthly income and expenses.
- Analyze payment method usage.
- Create visualizations to communicate financial insights.

## Tools & Technologies

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

The dataset contains 257 transactions with 6 original columns:

- Date
- Type
- Category
- Description
- Payment_Method
- Amount

Transaction breakdown:
- 240 expenses
- 17 income transactions

## Key Findings

- Total income: **5,921,140 MMK**
- Total expenses: **6,464,132 MMK**
- Net balance: **-542,992 MMK**
- Overall savings rate: **-9.17%**
- Housing was the largest expense category, representing **33.11%** of total expenses.
- December recorded the highest monthly expenses.
- July achieved the highest monthly income and the best monthly balance.
- Cash had the highest total expenditure, while WavePay had the highest transaction count.

## Visualizations

### Expense Category Distribution
![Expense Category Distribution](visualizations/expense_category_distribution.png)

### Expense Percentage by Category
![Expense Percentage by Category](visualizations/expense_percentage_by_category.png)

### Monthly Expenses
![Monthly Expenses](visualizations/monthly_expenses.png)

### Monthly Income vs Expenses
![Monthly Income vs Expenses](visualizations/monthly_income_vs_expenses.png)

### Monthly Financial Balance
![Monthly Financial Balance](visualizations/monthly_financial_balance.png)

### Monthly Savings Rate
![Monthly Savings Rate](visualizations/monthly_savings_rate.png)

### Payment Method Analysis
![Payment Method Analysis](visualizations/payment_method_analysis.png)

## Project Structure

```text
Project02_Personal_Expense_Analysis/
│
├── data/
│   └── personal_expenses.csv
│
├── notebooks/
│   └── personal_expense_analysis.ipynb
│
├── visualizations/
│   ├── expense_category_distribution.png
│   ├── expense_percentage_by_category.png
│   ├── monthly_expenses.png
│   ├── monthly_financial_balance.png
│   ├── monthly_income_vs_expenses.png
│   ├── monthly_savings_rate.png
│   └── payment_method_analysis.png
│
├── reports/
│   └── personal_expense_analysis_report.md
│
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas matplotlib seaborn jupyter
```

3. Open the project folder.
4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `notebooks/personal_expense_analysis.ipynb` and run the cells.

## Conclusion

This project demonstrates practical data analysis skills using Python, including data inspection, cleaning checks, grouping, aggregation, financial calculations, visualization, and reporting.