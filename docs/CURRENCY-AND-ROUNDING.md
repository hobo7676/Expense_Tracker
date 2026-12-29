# Currency and Rounding

## Purpose
Project-specific operating guidance for maintainers and contributors.

## Procedure and checks
Use one consistent currency unless the interface explicitly supports currency selection; never combine currencies in a single total. For financial-grade calculations, store minor units as integers or use decimal arithmetic rather than repeated binary floating-point additions. Keep raw values separate from formatted display. Test zero, fractional, large, and rounding-boundary amounts.

## Review
Revisit this guidance whenever the relevant application behavior changes. Document checks actually performed; do not imply that an unrun test has passed.
