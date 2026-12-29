# Expense Tracker architecture

## Overview
The application is a browser-based expense tracker. The UI accepts transaction details, application logic validates and classifies them, and local storage persists the transaction collection.

## Main data flow
1. User enters a transaction.
2. The form values are validated and normalized.
3. The transaction collection is updated.
4. The collection is serialized to local storage.
5. Dashboard totals, filters, and transaction rows are refreshed.

## Calculation principles
- Derive totals from the transaction collection.
- Keep income and expense amounts distinguishable.
- Apply filters to the displayed view without mutating stored data.
- Use consistent date parsing and formatting.

## Limitations
Local storage is browser- and device-specific. It does not provide account synchronization or server-side recovery.
