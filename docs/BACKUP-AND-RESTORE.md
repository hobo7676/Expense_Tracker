# Backup and Restore

## Purpose
Project-specific operating guidance for maintainers and contributors.

## Procedure and checks
Transactions are stored in browser local storage and are tied to a browser profile and device. Export CSV, save privately, date the filename, and verify the date range and row count. Treat exports as reports unless a tested import workflow exists. Clearing site data or switching profiles can make entries unavailable. Future import should validate schema, detect duplicates, preview, and roll back.

## Review
Revisit this guidance whenever the relevant application behavior changes. Document checks actually performed; do not imply that an unrun test has passed.
