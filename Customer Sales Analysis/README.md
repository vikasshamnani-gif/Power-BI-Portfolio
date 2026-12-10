# Customer & Sales Performance Analysis

## Project summary

A multi-page Power BI report built using a sample/tutorial dataset. The report explores sales performance across customers, products, locations and time, with additional analytical pages for forecasting, anomaly analysis and other built-in Power BI analytical visuals.

**Dataset:** Sample/tutorial data (not company data).  
**Tool:** Microsoft Power BI Desktop.  
**Report pages:** 14 pages are present in the PBIX definition, including a hidden tooltip page and two pages currently named `Page 1` and `Page 2`. Some page contents and configurations still need a final review.

## Data model inventory

| Table | Fields supplied / identified |
|---|---|
| Customer Data | Customer ID, Customer Name, Email |
| Date | Date ID, Delivery Date, Delivery Date (Bins), Delivery Year, Shipping Date, Shipping Year |
| Location Data | Address, City, Country, Location ID, Postal Code, Regions |
| Product Data | Category Name, Product ID, Product Name |
| Fact Sales Data | Customer ID, Date ID, Location ID, Price per Unit, Product ID, Quantity, Sales, Sales Rating |
| Key Measures | Dedicated measures table |

The relationship directions, cardinalities, active/inactive date relationships and exact model structure should be documented after reviewing Model view. Do not assume a star schema until verified.

## Measures identified from the project description

- Average Sales
- Cumulative Sales by Delivery Date
- Cumulative Sales by Shipping Date
- Customer Count by Category
- Quantity Sold
- Rating Colour
- Total Sales
- Total Sales with Tax

Exact DAX expressions and calculation logic are not yet documented. Add them to `docs/DAX-MEASURES.md` only after verifying them in Power BI Desktop.

## Report page inventory

The PBIX report definition contains these named pages:

1. Sales Analysis
2. Product Details
3. Grouping and Binning
4. Product Performance
5. Reference line and Error bar
6. Refrence lines and Error Bar
7. Anomalies
8. Forecast
9. Key Influencers
10. Decomposition Tree
11. Smart Narrative
12. Tooltip (hidden tooltip page)
13. Page 1
14. Page 2

The two reference-line pages and the two generically named pages should be reviewed in Power BI Desktop to decide whether to rename, consolidate or retain them. The page inventory is based on the PBIX report definition; it is not a claim that every page is complete or interview-ready.

## Selected features to review and explain

- KPI cards and category/product analysis
- Shipping-date and delivery-date cumulative sales analysis
- Grouping and binning
- Product performance scatter analysis
- Reference lines and error bars
- Anomaly detection
- Forecasting
- Key Influencers
- Decomposition Tree
- Smart Narrative
- Tooltip page

## Repository contents

- `Customer-Sales-Analysis.pbix` — source report supplied for this portfolio
- `docs/PROJECT-DOCUMENTATION.md` — project documentation outline
- `docs/DATA-MODEL.md` — model documentation worksheet
- `docs/DAX-MEASURES.md` — DAX documentation worksheet
- `docs/REPORT-PAGES.md` — report-page inventory and review checklist
- `assets/screenshots/` — add exported screenshots of report pages here

## Privacy and publication checklist

Before publishing this repository publicly:

1. Confirm that the sample dataset contains no real customer names, email addresses, addresses or other personal information.
2. If any personal data is present, replace it with synthetic values in the source data and refresh the report.
3. Check screenshots for visible personal information.
4. Confirm that the PBIX opens correctly in Power BI Desktop after sanitisation.
5. Only then upload the PBIX and screenshots to a public GitHub repository.

## Current limitations

- GitHub previews images and Markdown, but does not run an interactive Power BI report.
- Visitors need Power BI Desktop to interact with the downloaded PBIX.
- A video walkthrough is intentionally not included yet.
- The PDF/project report and screenshots should be finalised after the page-by-page review.

- 

## Dashboard Previews

### 1. Sales Analysis
Overview of sales performance, KPIs and cumulative sales trends.

![Sales Analysis](Customer%20Sales%20Analysis/Assets/Screenshots/01-Sales-Analysis.png)

### 2. Product Details
Detailed analysis of product-level sales and customer metrics.

![Product Details](Customer%20Sales%20Analysis/Assets/Screenshots/02-Product-Details.png)

### 3. Product Performance
Visual analysis of product performance.

![Product Performance](Customer%20Sales%20Analysis/Assets/Screenshots/03-Product-Performance.png)

### 4. Forecast
Sales forecasting and trend analysis.

![Forecast](Customer%20Sales%20Analysis/Assets/Screenshots/04-Forecast.png)

### 5. Key Influencers
Analysis of factors influencing the selected outcome.

![Key Influencers](Customer%20Sales%20Analysis/Assets/Screenshots/05-Key-Influencers.png)

### 6. Decomposition Tree
Breakdown of sales across different dimensions.

![Decomposition Tree](Customer%20Sales%20Analysis/Assets/Screenshots/06-Decomposition-Tree.png)





