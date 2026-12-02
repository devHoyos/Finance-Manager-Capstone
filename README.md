# Finance Manager Capstone

I built this web application for my Computer Programming Analysis capstone at Valencia College. It brings checking accounts, savings accounts, credit cards, and transactions into one place. Account balances are calculated from the transactions users record.

**Built with** C#, ASP.NET Core MVC, ASP.NET Core Identity, Entity Framework Core, SQL Server, and Chart.js.

## What I built

- **Dashboard** with account balances, credit card debt, credit utilization, spending by category, and payment reminders.
- **Accounts page** with expandable details for checking, savings, and credit cards.
- **Transaction history** with date grouping and filters for income, expenses, transfers, and credit card payments.
- **User sign-in** with financial records scoped to the signed-in user.

## Manual QA: Transfers, credit card payments, and spending totals

I entered six test transactions: a $2,000 paycheck, a $150 grocery purchase, a $500 transfer to savings, a $200 dining charge, a $50 credit card payment, and a $100 transfer back to checking.

![Transaction history showing all six test entries, with the $100 transfer and $50 credit card payment at the top](transactions.png)

| Dashboard result | Expected and observed |
|---|---:|
| Checking balance | $1,400 |
| Savings balance | $400 |
| Credit card debt | $150 |
| Credit utilization | 7.5% |
| Monthly spending | $350 |

![Dashboard showing account balances, 7.5% credit utilization, and $350 in spending across dining and groceries](dashboard.png)

The transaction history showed all six entries. The spending chart counted the $150 grocery purchase and the $200 dining charge. Both transfers and the card payment affected account balances and were excluded from the spending total.

I also manually checked transaction filtering, invalid amount and category handling, balance updates after deleting a transaction, and whether a second test user could see the first user's records.
