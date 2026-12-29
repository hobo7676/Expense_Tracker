# Expense Tracker deployment checklist

## Before publishing
- [ ] Verify income and expense creation.
- [ ] Test blank, zero, negative, and decimal amounts.
- [ ] Confirm totals and category breakdowns after edits and deletions.
- [ ] Test date and category filters.
- [ ] Export CSV and inspect values containing commas or quotes.
- [ ] Check responsive layout and keyboard navigation.
- [ ] Refresh and verify local data persistence.

## Release
- [ ] Publish the intended branch.
- [ ] Open the app in a clean browser session.
- [ ] Check the browser console for blocking errors.
- [ ] Document that browser-local data is not synced between devices.

## After release
- [ ] Record calculation or display issues.
- [ ] Re-run CRUD and export checks after fixes.
