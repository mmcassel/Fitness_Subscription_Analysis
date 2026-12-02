# Fitness Subscription Analysis

Self-directed practice projects analyzing a fitness subscription business, using Python (pandas, matplotlib, seaborn) and SQL (SQLite).

## Data
Fitness subscription dataset provided by TripleTen: 9,300 customers and 64,979 transactions from January 2024 to January 2026.
- **customers**: subscription plan, country, acquisition channel, and customer acquisition cost (CAC)
- **transactions**: date, revenue, transaction type, and product

## Projects

| Notebook | Question | Key finding |
|---|---|---|
| `Fitness_Subscription_Analysis.ipynb` | How is revenue generated, and how quickly does each plan recover its acquisition cost? | Subscriptions are 77.3% of revenue; Basic customers take over 6 months to recover their CAC. |
| `Customer_Cancellation_Analysis.ipynb` | When do customers cancel, and does it differ by plan? | Cancellations peak sharply at month 3; plan level has no effect on cancel rate or timing. |
| `Acquisition_Channel_Value_Analysis.ipynb` | Which acquisition channels bring in the most valuable customers? | Revenue and retention are nearly identical across channels, so CAC drives value: Referral returns 2.72× its cost, Influencer only 1.03×. |
| `Fitness_Subscription_SQL.ipynb` | Ten interview-style SQL questions on the same data | Covers aggregation, joins, subqueries, CTEs, date functions, and window functions; results cross-checked against the pandas analyses. |

## Tools
Python (pandas, matplotlib, seaborn), SQL (SQLite), Jupyter notebooks in VS Code

## How to run
1. Clone this repository.
2. Open the notebooks in Jupyter (Anaconda includes all required libraries).
3. Run each notebook from top to bottom. The SQL notebook builds its SQLite database automatically.