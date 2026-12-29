# Expense tracker edge cases

- Amount is blank, zero, negative, or not numeric.
- Amount contains decimal places.
- Description contains commas, quotes, or line breaks.
- Date is invalid or in an unexpected format.
- Category has leading or trailing spaces.
- The transaction list is empty.
- Filters return no results.
- A transaction is edited while filters are active.
- Stored JSON is malformed.

Check that calculations remain correct and user input is not silently discarded.
