# Report Design and Visualisations
## Employee Performance & Workforce Analytics

### 1. Report Overview

The Power BI report contains three pages, each serving a different analytical purpose.

### 2. Page 1: Key Data Points and Employee Performance

This page contains:
- KPI card visuals.
- Slicers for interactive filtering.
- A table displaying year, revenue and customer information.
- Employee and sales performance-related visual elements.

Fields referenced include:
- Total Revenue
- Quantity
- Customer_ID
- Product Name
- Product Category
- State
- Employee ID
- Year
- Quarter

### 3. Page 2: Top and Bottom Items

This page contains eight column charts and a year slicer.

**Top 5 analysis**
- Top 5 Products by Revenue
- Top 5 Product Categories by Revenue
- Top 5 Employees by Revenue
- Top 5 States by Revenue

**Bottom 5 analysis**
- Bottom 5 Products by Revenue
- Bottom 5 Product Categories by Revenue
- Bottom 5 Employees by Revenue
- Bottom 5 States by Revenue

The report uses Top N filtering to identify the top five products and compares revenue across the relevant categories.

### 4. Page 3: AI Visuals

This page includes:

**Revenue Comparison by Quarter**
- Pie chart visual.
- Uses Quarter from Transaction Data.
- Uses an Average aggregation of Total Revenue in the saved visual definition.

**Key Influencers**
- Power BI Key Influencers visual.
- Uses Total Revenue as the target field.
- Uses Product Name as an explanatory field.

### 5. Interactive Features

- Slicers for filtering report data.
- Visual-level Top N filtering.
- Cross-visual interactions.
- AI-powered analytical visualisation through Key Influencers.

### 6. Conclusion

The report combines KPI reporting, comparative analysis and AI-powered exploration to present sales and employee-related insights in an interactive format.