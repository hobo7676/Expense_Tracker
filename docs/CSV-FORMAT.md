# Expense CSV export format

## Expected columns
The export should represent the current transaction fields: identifier, description, amount, type, category, and date.

## Formatting guidance
- Include a header row.
- Quote values containing commas, quotes, or line breaks.
- Escape embedded quotes by doubling them.
- Keep amount values numeric in the CSV.
- Use a consistent date representation.
- Neutralize spreadsheet formula-like text before export.

## Verification
Test descriptions and categories containing commas and quotation marks. Compare exported totals with the dashboard for the same record set.
