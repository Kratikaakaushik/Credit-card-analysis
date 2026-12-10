# Credit Card Spend & Repayment Analysis (Python)

Exploratory analysis of credit card data for a bank: how much customers spend, what they spend it on,
how they repay, and how the bank earns interest. Built in a Jupyter notebook with pandas and matplotlib.

## Data
The data comes from a course case study and is **not included** in this repository.
The notebook reads three CSV files:

| File | Contents | Size |
|---|---|---|
| `Customer Acqusition.csv` | Customer ID, age, city, card type (Gold / Silver / Platinum), limit, company, segment | 100 customers |
| `spend.csv` | Customer, date, spend category, amount | 1,500 rows |
| `Repayment.csv` | Customer, date, amount | 1,500 rows (after removing blank rows) |

## What the notebook covers
1. **Data cleaning**
   - Removed blank rows and a blank column, fixed the "Platimum" spelling, converted dates
   - Ages under 18 replaced with the mean age
   - Spend above the card limit replaced with 50% of the limit
   - Repayment above the limit replaced with the limit
2. **Summaries**: distinct customers and categories, average monthly spend and repayment,
   monthly bank profit at 2.9% interest, top 5 product types, top city, top age group, top 10 customers by repayment
3. **City-wise spend on each product, by year**, with charts
4. **Graphs**: monthly spend by city, yearly air ticket spend, monthly spend by product (seasonality)
5. **User-defined function** that returns the top 10 repaying customers in each city
   for a chosen card type (Gold / Silver / Platinum) and period (yearly or monthly)

## Key findings
- Cochin has the highest spend (about ₹4.6 crore) and Delhi the lowest
- Petrol, Camera and Food are the top spend categories
- Spending is highest in the first months of the year and falls in the second half
- On average, customers repay more each month than they spend
- The 45-54 age group spends the most (this depends on how ages under 18 were filled in)

## Tools
Python, pandas, matplotlib

## Files
- `Credit_Card_Analysis.ipynb` - full analysis with code, outputs and charts
