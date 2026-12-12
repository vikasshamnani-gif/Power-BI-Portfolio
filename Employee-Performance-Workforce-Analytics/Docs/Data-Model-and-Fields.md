# Data Model and Fields
## Employee Performance & Workforce Analytics

### 1. Overview

The report references five data tables in its visual definitions. These tables provide information about sales, products, customers, employees and transactions.

### 2. Tables and Fields Identified

#### Sales Data
Fields referenced in report visuals:
- Order_ID
- Customer_ID
- Product_ID
- Employee_ID
- Quantity
- Discount
- Unit Price
- Total Revenue

#### Product Data
Fields referenced:
- Product Name
- Product Category

#### Customer Profile Data
Fields referenced:
- State

#### Sales Employee Data
Fields referenced:
- Employee ID
- first_name

#### Transaction Data
Fields referenced:
- Year
- Quarter

### 3. Data Usage

| Data Table | Analytical Use |
|---|---|
| Sales Data | Revenue and quantity analysis |
| Product Data | Product and category comparisons |
| Customer Profile Data | State-level analysis |
| Sales Employee Data | Employee revenue comparisons |
| Transaction Data | Year and quarter analysis |

### 4. Important Notes

- The fields listed above are identified from the report's visual definitions and saved DAX query.
- This is not necessarily a complete inventory of every column in the underlying data model.
- The exact relationships, cardinality and filter directions have not yet been independently verified.
- The report uses fields from multiple tables to support its visualisations.

### 5. Conclusion

The report combines sales, product, customer, employee and transaction information to support workforce and revenue analysis.