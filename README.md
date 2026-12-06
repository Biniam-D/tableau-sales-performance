# Sales Performance Analysis — Tableau

An interactive Tableau dashboard and story that analyze sales revenue, cost, and profit by region, state, product category, and month.

**[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/biniam.d5738/viz/SalesPerformanceAnalysis_17966009074390/RevenuebyRegionBiniamDegaga)**

**Tools:** Tableau (relational data model, calculated fields, parameters, table calculations, LOD expressions, maps, reference lines and trend lines)

## Data

- **Source:** Regional Sales workbook (`Regional_Sales.xlsx`), five related sheets: Sales Orders, Customers, Store Locations, Regions, and Categories
- **Scope:** 7,983 orders from June 2018 to December 2020, across 367 stores in 45 states and 47 product categories
- **Totals:** about $82.6M in revenue and $30.9M in net profit

## Key findings

- **West leads every region** in profit (about $10.9M), followed by South ($9.8M), Midwest ($6.6M), and Northeast ($3.6M).
- **Profit margin is steady at about 37%** across regions. Differences in profit come from sales volume, not pricing or cost.
- **California is the top state**, with about $17M in revenue, far ahead of any other state.
- **No single category dominates.** Tech Accessories (3.2%) and Office Furniture (3.0%) lead, and most categories each contribute 1.5–2.6% of revenue.

## Methods

- **Data model:** joined the Sales Orders sheet to the Customers, Store Locations, Regions, and Categories sheets
- **Calculated fields:** Total Revenue, Total Cost, Net Profit, Profit Margin, and a Performance Category tier based on margin
- **Parameter:** a metric selector that switches charts between revenue, profit, and quantity
- **Table calculations:** running total (cumulative revenue) and percent of total (category share)
- **LOD expression:** `{ FIXED [State] : COUNT([OrderNumber]) }` for order counts by state
- **Analytics:** average reference lines and trend lines by region
- **Geospatial:** state-level filled map of the selected metric
- **Presentation:** an Overall Sales Performance dashboard with KPIs, plus a Tableau story

## Visualizations

### Profit by Region
Bar chart sorted in descending order, driven by the metric selector.
![Profit by Region](images/profit_by_region.png)

### Cumulative Revenue Over Time by Region
Line chart using a running total table calculation.
![Cumulative Revenue](images/cumulative_revenue_by_region.png)

### Revenue vs Profit Margin
Scatter plot by state: point size shows order quantity, color shows region, with average reference lines and regional trend lines.
![Revenue vs Profit Margin](images/revenue_vs_profit_margin.png)

### Revenue Contribution by Category
Treemap with percent of total revenue for each category.
![Revenue by Category](images/revenue_by_category.png)

### State Level Performance
Filled map of the selected metric by state.
![State Map](images/state_map.png)

### Revenue vs Profit Over Time
Dual-axis line chart of total revenue and net profit by month, June 2018 to December 2020.
![Revenue vs Profit Over Time](images/revenue_vs_profit_over_time.png)

## Files

- `sales_performance.twbx` — packaged Tableau workbook (open in Tableau Desktop or Tableau Public)
- [Interactive version on Tableau Public](https://public.tableau.com/app/profile/biniam.d5738/viz/SalesPerformanceAnalysis_17966009074390/RevenuebyRegionBiniamDegaga)
- `images/` — individual chart images
