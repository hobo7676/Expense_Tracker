Expense Tracker — QA Test Plan

## Transactions
- Add a valid income and a valid expense; verify both appear in the transaction list.
- Try zero, negative, and non-numeric amounts; verify invalid amounts are rejected.
- Delete a transaction and verify the list and summary totals update.
- Refresh the page and verify transactions persist.

## Date and category filters
- Add transactions on different dates and categories.
- Filter by month and by transaction type independently.
- Combine month and type filters; verify only matching transactions remain.
- Check the default date near local midnight and confirm it uses the device's calendar date.

## Calculations
- Verify income total, expense total, and balance using a small hand-calculated dataset.
- Verify category percentages add to approximately 100% (rounding may cause a one-point difference).
- Verify an empty expense set displays the empty breakdown state rather than NaN.

## CSV export
- Export transactions containing commas, quotes, and Unicode text.
- Test descriptions beginning with `=`, `+`, `-`, and `@`; verify spreadsheet software treats them as text.
- Verify the CSV header is present when there are no transactions.

## Environment
Run in a modern browser with JavaScript and localStorage enabled. Use a clean browser profile for repeatable tests.