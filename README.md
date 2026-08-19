## Banking Client & Risk Analytics Dashboard

An end-to-end analytics project that explores a banking client dataset in Python, then visualizes client, loan, deposit, and risk profiles through an interactive 4-page Power BI dashboard.

## Screenshots
## Home — Executive Overview
![home](screenshot/home.png)
## Loan & Deposit — Product Portfolio
![loan_deposit](screenshot/loan_deposit.png)
## Deposit Analysis
![deposit_analysis](screenshot/deposit_analysis.png)
## Summary — Risk & Client Insights
![summary](screenshot/summary.png)

## 🧭 Overview

This project analyzes 2,900+ banking clients to surface patterns in deposits, loans, risk weighting, and client segmentation. Raw client data was explored and cleaned in Python (Pandas), then modeled and visualized in Power BI to give a consolidated, filterable view across client demographics, loan/deposit behavior, and risk profiling — including an AI-powered Key Influencers visual to identify what drives deposit levels.

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| Data Exploration & Cleaning | Python (Pandas, Matplotlib, Seaborn) |
| Visualization | Power BI (DAX, Power Query) |

## 🐍 Python EDA (Exploratory Data Analysis)

Two notebook iterations (`python/BankEDA (Version 1).ipynb`, `python/BankEDA (Version 2).ipynb`) cover:
- Data profiling — shape, dtypes, missing values, descriptive statistics
- Feature binning — created an **Income Band** column (Low/Mid/High) from Estimated Income using `pd.cut`
- Date handling — parsed `Joined Bank` into proper datetime format
- Correlation analysis across numerical fields (Bank Deposits, Saving Accounts, Superannuation, Credit Card Balance, Bank Loans, Business Lending, etc.), with scatterplots for key variable pairs

**Key EDA insights:**
- Strong correlation between Bank Deposits and Saving Accounts, suggesting overlapping financial behavior
- Age and Estimated Income show moderate correlation with savings/checking/superannuation balances — consistent with typical financial lifecycle patterns
- Properties Owned correlates weakly with banking variables, implying external factors (location, market conditions) drive ownership more than banking behavior
- Business Lending shows a moderate link to Bank Loans but is largely uncorrelated with deposit/property metrics — suggesting a distinct customer subset

## 📊 Power BI Dashboard

A 4-page interactive dashboard built on the cleaned dataset (2.94K clients):

1. **Home — Executive Overview**: Total Clients, Avg. Estimated Income, Total Bank Deposits ($2.015bn), Total Bank Loans ($1.8bn), Avg. Risk Weighting gauge, Loyalty Tier split, Clients by Nationality, Fee Structure by Loyalty (treemap), Client acquisitions over time
2. **Loan & Deposit — Product Portfolio**: Total Bank Loan ($1.77bn), Total Bank Deposits ($2.01bn), Avg. Credit Card Balance, Avg. Property Owned, Loans vs. Deposits by Loyalty Tier, Credit Card Count Distribution, Account Types by Fee Structure, Loan/Deposit by Nationality (pivot table)
3. **Deposit Analysis**: Total Superannuation, Avg. Saving Accounts, Total Deposits, Deposit Amount Distribution, Deposit & Saving Trend by Join Year, Average Deposits by Loyalty Tier (funnel), Superannuation by Age Group
4. **Summary — Risk & Client Insights**: Avg. Risk Score (2.25), Total Business Lending ($2.60bn), Total Property Owned, High/Medium Risk Client counts, Business Lending by Nationality, Avg. Risk Score by Fee Structure, and an **AI Key Influencers visual** identifying what drives Bank Deposits up or down

## 🔑 Key Insights

- Clients with a Risk Weighting of 1 or less see average Bank Deposits decrease by ~406.6K, per the Key Influencers analysis
- Jade-tier clients hold the highest combined loan and deposit balances among loyalty tiers
- High fee-structure accounts hold the largest share of checking/savings/foreign currency balances
- European clients represent the largest nationality segment by client count and business lending volume

## 📁 Repository Structure
```
├── data/                    # Raw client dataset (banking-clients.csv)
├── python/                  # EDA notebooks (Pandas, correlation analysis, feature binning)
├── power bi/                # .pbix dashboard file
├── screenshot/              # Dashboard page screenshots
└── README.md
```

## 🚀 How to Reproduce

1. Open `python/BankEDA (Version 2).ipynb` in Jupyter and run against `data/banking-clients.csv` to reproduce the EDA
2. Open `power bi/banking_project.pbix` in Power BI Desktop
3. Refresh the data source to point to your local copy of `data/banking-clients.csv`

---
**Author:** Mo Talha Khan
