# Contributing

Contributions to Expense Tracker are welcome.

## Local setup
Clone the repository and open `index.html` in a current browser. The app uses vanilla HTML, CSS and JavaScript and does not require a build step.

## Good first contributions
- Improve transaction form validation.
- Add useful date and category filters.
- Improve monthly summaries and category breakdowns.
- Make CSV export robust for commas, quotes and newlines.
- Improve keyboard access and small-screen layouts.

## Manual test checklist
- Add an income transaction and an expense transaction.
- Verify balance equals income minus expenses.
- Filter by transaction type and month.
- Confirm category totals include expenses only.
- Delete a transaction and verify all summaries update.
- Export transactions and inspect the resulting CSV.
- Reload the page and confirm saved transactions remain.

## Data and privacy
Transactions are stored in browser localStorage. They are not synced to a bank or remote service. Avoid adding real financial or personal data to screenshots and test fixtures.

## Pull requests
Describe the change, include reproduction or testing steps, and keep each pull request focused.
