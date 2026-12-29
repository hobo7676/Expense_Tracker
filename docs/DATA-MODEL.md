# Data model

Each transaction is stored as an object with:
- `id`: browser-generated unique identifier
- `description`: short user-entered label
- `amount`: positive numeric amount in INR
- `type`: `income` or `expense`
- `category`: user-selected category
- `date`: ISO calendar date (YYYY-MM-DD)

The dashboard balance is calculated as income minus expenses for the selected period. No financial account credentials or bank data are collected.
