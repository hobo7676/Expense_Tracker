# Maintenance guide

## Routine checks
- Test income and expense creation.
- Verify totals after edits and deletions.
- Check category and date filters.
- Test CSV export with special characters.
- Inspect browser console errors.
- Test empty and populated storage states.

## Storage changes
1. Record the existing local-storage key and transaction schema.
2. Define defaults for older records before adding fields.
3. Test parsing and migration with copied sample data.
4. Avoid clearing user storage as a routine troubleshooting step.

## Recovery limitation
Data in browser local storage may be lost when site data is cleared or the browser profile is removed. Users should export important records regularly.
