# Expense Tracker CRUD regression test cases

| Area | Test | Expected result |
|---|---|---|
| Create | Add a valid expense | Transaction appears |
| Create | Add a valid income | Income total increases |
| Create | Enter a negative amount | Save is rejected |
| Create | Leave description blank | Save is rejected |
| Read | Refresh the page | Saved transactions return |
| Update | Change an amount | Totals recalculate |
| Update | Change transaction type | Totals adjust |
| Delete | Delete one transaction | Only that transaction is removed |
| Filter | Select a category | Matching entries appear |
| Export | Export CSV | Current transaction data is exported |

Use a small known dataset and calculate expected totals independently. Include different dates when testing date filters.
