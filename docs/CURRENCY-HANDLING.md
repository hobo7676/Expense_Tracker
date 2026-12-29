# Currency handling

## Storage
Keep monetary amounts as numeric values in the transaction model. Do not store display strings such as currency symbols as the canonical amount.

## Display
Apply currency formatting at the presentation layer. Keep the currency choice consistent across totals, transaction rows, and exports.

## Precision
Be explicit about decimal precision. For financial calculations, consider integer minor units or a decimal arithmetic strategy if rounding errors become material.

## Scope
The current project should clearly communicate which currency its amounts represent. Do not combine transactions in different currencies without an explicit conversion policy.
