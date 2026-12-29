# Expense validation rules

## Required fields
- Description must contain non-whitespace text.
- Amount must be a finite number greater than zero.
- Type must be a supported income or expense value.
- Date must be a valid date value.
- Category should be selected or entered consistently.

## Validation behaviour
1. Trim descriptions before saving.
2. Reject blank, zero, negative, or non-numeric amounts.
3. Avoid silently converting invalid values to zero.
4. Preserve entered values when showing validation feedback.
5. Ensure edits update the selected transaction.

## Regression checks
- Valid income and expense records can be saved.
- Invalid amounts are rejected.
- Totals update after create, edit, and delete.
- Filtering does not change saved transactions.
- Data remains after refreshing the page.
