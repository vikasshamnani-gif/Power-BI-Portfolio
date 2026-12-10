# Project Documentation — Customer & Sales Performance Analysis

> Working document. Complete or verify the sections marked **To verify** before treating this as final portfolio documentation.

## 1. Project overview

**Project:** Customer & Sales Performance Analysis  
**Platform:** Microsoft Power BI Desktop  
**Dataset:** Sample/tutorial dataset

This report is designed to explore sales performance across customers, products, locations and dates. The PBIX contains multiple report pages, including sales analysis, product details, time-based analysis and advanced analytical visuals.

## 2. Business questions

The following are proposed questions suggested by the available fields and report-page names. Confirm that each is actually answered by the report before publishing:

- How are sales distributed across product categories and products?
- How do sales and quantities vary across customers and locations?
- How do cumulative sales evolve by delivery date and shipping date?
- Which products or categories contribute most to sales?
- What patterns or unusual observations are visible in sales?
- What future trend does the report forecast?
- Which factors are associated with Sales Rating?

## 3. Data sources and model

The project description identifies five data tables plus a dedicated measures table:
- Customer Data
- Date
- Location Data
- Product Data
- Fact Sales Data
- Key Measures

See `DATA-MODEL.md` for the field inventory and relationship-review checklist.

## 4. Measures and calculations

Measures identified by the project owner:
- Average Sales
- Cumulative Sales by Delivery Date
- Cumulative Sales by Shipping Date
- Customer Count by Category
- Quantity Sold
- Rating Colour
- Total Sales
- Total Sales with Tax

See `DAX-MEASURES.md`. Paste the exact formulas from Power BI Desktop and document their logic before publishing.

## 5. Report pages

The PBIX contains 14 pages in its report definition. See `REPORT-PAGES.md` for the inventory and review checklist.

## 6. Key insights and recommendations

**To verify:** Add only findings that can be demonstrated from the report and dataset. Avoid inventing business conclusions from sample data.

For each finding, document:
1. What the visual shows.
2. The relevant segment, date range or filter context.
3. Why the finding matters.
4. A reasonable business action or recommendation.
5. Any limitation of the sample dataset.

## 7. Technical skills demonstrated

Potential skills to list after verification:
- Power BI Desktop
- Data modelling and relationships
- Power Query
- DAX measures
- Time-based analysis
- Interactive report design
- Forecasting and anomaly-analysis visuals
- Key Influencers and Decomposition Tree visuals

Do not list a skill as independently implemented until you can explain what you did and how it works.

## 8. Limitations

- The dataset is sample/tutorial data, not actual company data.
- Findings should not be presented as real-world company performance.
- The report is not hosted as an interactive web dashboard.
- A walkthrough video has not been added yet.

## 9. Publication checklist

- [ ] Validate and anonymise all customer information.
- [ ] Verify model relationships and cardinality.
- [ ] Document exact DAX formulas.
- [ ] Review all 14 report pages.
- [ ] Export clean screenshots.
- [ ] Add evidence-based insights.
- [ ] Reopen the sanitised PBIX and test interactions.
- [ ] Upload only the sanitised version to the public repository.
