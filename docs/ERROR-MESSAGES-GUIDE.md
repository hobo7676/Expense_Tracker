# Error Messages Guide

## Project guidance
Use plain messages such as “Enter a description for this transaction,” “Enter a valid amount,” “Choose a category,” and “Choose a valid transaction date.” Identify the field and next action, preserve valid form values, and never expose stack traces or storage keys. Ensure documented amount rules match whether zero-value transactions are supported.

## Maintenance note
Keep this document aligned with implemented behavior. Record only verification that was actually performed, and use fictional data when testing.
