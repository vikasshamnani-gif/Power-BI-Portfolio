# Data Model — Review Worksheet

## Tables and fields

| Table | Fields |
|---|---|
| Customer Data | Customer ID; Customer Name; Email |
| Date | Date ID; Delivery Date; Delivery Date (Bins); Delivery Year; Shipping Date; Shipping Year |
| Location Data | Address; City; Country; Location ID; Postal Code; Regions |
| Product Data | Category Name; Product ID; Product Name |
| Fact Sales Data | Customer ID; Date ID; Location ID; Price per Unit; Product ID; Quantity; Sales; Sales Rating |
| Key Measures | Dedicated measures table |

## Relationship review — complete from Model view

| From table/column | To table/column | Cardinality | Active? | Cross-filter direction |
|---|---|---|---|---|
| To verify | To verify | To verify | To verify | To verify |
| To verify | To verify | To verify | To verify | To verify |
| To verify | To verify | To verify | To verify | To verify |
| To verify | To verify | To verify | To verify | To verify |

## Questions to resolve

- Is Fact Sales Data the central fact table?
- Are Customer, Date, Location and Product dimension tables?
- Are relationships one-to-many from dimensions to fact?
- Is the Date table marked as a date table?
- Are there separate active/inactive relationships for delivery date and shipping date?
- Are any relationships bidirectional?
- Are keys unique on the dimension side?
- Are there blanks or unmatched keys?

**Important:** Do not describe the model as a star schema until the actual relationships have been checked.
