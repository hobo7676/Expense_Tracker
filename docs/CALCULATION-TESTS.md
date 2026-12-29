# Calculation test scenarios

Use these examples to check the dashboard calculation logic.

| Transactions | Expected income | Expected expenses | Net |
|---|---:|---:|---:|
| Income 100, expense 40 | 100 | 40 | 60 |
| Income 250, income 50 | 300 | 0 | 300 |
| Expense 25, expense 75 | 0 | 100 | -100 |
| No transactions | 0 | 0 | 0 |

## Additional scenarios
- Decimal amounts should not be accidentally rounded during calculation.
- Filtering should not change the underlying stored totals unless the UI explicitly displays filtered totals.
- Editing a transaction should replace its previous contribution.
- Deleting a transaction should remove its contribution.
- Income and expense types should remain correctly classified after editing.
