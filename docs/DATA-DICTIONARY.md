# Expense data dictionary

| Field | Meaning | Validation guidance |
|---|---|---|
| id | Internal transaction identifier | Stable and unique |
| description | Transaction description | Non-empty after trimming |
| amount | Monetary amount | Finite positive number |
| type | Income or expense | Supported value only |
| category | Transaction category | Consistent category label |
| date | Transaction date | Valid date value |

## Calculation notes
Store amount as a number rather than a formatted currency string. Apply currency formatting only when displaying values. Keep date storage and display formats distinct.

## Change management
When adding fields, update transaction creation, editing, filtering, persistence, and CSV export together.
