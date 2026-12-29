# Security review notes

## Transaction input
- Treat descriptions and categories as untrusted text.
- Render user content safely without interpreting it as HTML.
- Validate amounts as finite positive numbers.
- Avoid using user-provided strings to build executable code.

## CSV export
- Quote values containing delimiters, quotes, or line breaks.
- Escape embedded quotation marks.
- Neutralize spreadsheet formula-like text before export.
- Avoid exporting more personal information than necessary.

## Browser storage
Local storage is not encrypted by this application. Avoid storing bank credentials, card numbers, or authentication secrets.
