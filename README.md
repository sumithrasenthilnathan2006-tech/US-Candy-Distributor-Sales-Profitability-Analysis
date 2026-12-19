# US Candy Distributor Sales & Profitability Analysis

## Project Overview
This project focuses on analysing sales and profitability data for a US candy distributor to support business decision-making.

The project uses four datasets: Candy Sales, Candy Products, Candy Factories, and Candy Targets.

Three tools were used:
- Microsoft Excel
- MySQL
- Microsoft Power BI

Excel was used for data cleaning, KPI calculations, business analysis, and dashboard creation. MySQL was used for database management and SQL-based analysis. Power BI was used to build interactive dashboards for monitoring business performance.

**Domain:** Retail Sales Analytics

## Project Objectives
- Analyse sales and profitability performance.
- Clean and prepare datasets for business analysis.
- Calculate key performance indicators.
- Analyse product-wise sales and profitability.
- Compare regional and division performance.
- Evaluate factory-level performance.
- Examine shipping mode performance.
- Compare actual sales against assigned targets.
- Develop interactive Excel and Power BI dashboards.
- Provide data-driven business recommendations.

## Dataset Description
The project uses four datasets:

1. **Candy Sales Dataset:** Sales transactions, revenue, units sold, gross profit, orders, and shipping details.
2. **Candy Products Dataset:** Product-related information for product-wise sales and profitability analysis.
3. **Candy Factories Dataset:** Factory information for factory-level performance analysis.
4. **Candy Targets Dataset:** Sales target information for target achievement analysis.

## Tools & Technologies

**Microsoft Excel**
- Data cleaning and preparation
- Lookup functions
- KPI calculations
- Pivot Tables
- Charts and interactive dashboards

**MySQL**
- Database creation and management
- SQL joins and aggregate functions
- Common Table Expressions (CTEs)
- Window functions
- SQL views

**Power BI**
- Power Query
- Data modelling and relationships
- DAX measures
- Interactive dashboards
- Slicers, drill-through, bookmarks, and tooltips

## Project Methodology
1. Data Understanding
2. Data Preparation
3. SQL Database Management
4. Business Analysis
5. KPI Development
6. Dashboard Development
7. Business Interpretation
8. Documentation and Presentation

## Excel Analysis

Excel was used for data cleaning, KPI calculations, and business analysis.

**Key Performance Indicators**
- Total Revenue
- Total Units Sold
- Total Gross Profit
- Profit Margin
- Number of Orders

**Business Analysis**
- Product performance
- Regional and factory performance
- Target achievement
- Shipping mode analysis

**Visualizations Created**
- Column Chart
- Line Chart
- Pie Chart
- Scatter Chart
- Heat Map
- Combo Chart

The interactive Excel dashboard includes KPI summary cards, charts, slicers, and a timeline.

## MySQL Analysis

Created the MySQL database:

`candy_sales_analysis`

SQL analysis covered:
- Product-wise sales and gross profit
- Division performance
- Regional sales performance
- Factory-wise sales and profitability
- Shipping mode analysis
- Target achievement analysis

**Advanced SQL Techniques**
- Joins
- Aggregate Functions
- Common Table Expressions (CTEs)
- Window Functions
- Views

**SQL Views Created**
1. `product_performance_view`
2. `regional_performance_view`
3. `factory_analysis_view`
4. `target_achievement_view`

## Power BI Analysis

Power BI was used to develop an interactive business reporting solution.

**Key DAX Measures**
- Total Revenue
- Total Gross Profit
- Total Units Sold
- Total Orders
- Profit Margin
- Target Achievement
- Variance
- Average Selling Price
- Gross Profit per Unit

**Dashboard Pages**
1. Executive Dashboard
2. Product Performance Dashboard
3. Regional Performance Dashboard
4. Factory & Operations Dashboard
5. Target Achievement Dashboard

**Interactive Features**
- Year, region, division, and product slicers
- Synced slicers across dashboard pages
- Factory Details drill-through
- Sales Tooltip
- Bookmarks and page navigation
- Cross-page filtering

## Key Business Metrics

**Excel KPI Summary**

| KPI | Value |
|---|---:|
| Total Revenue | $141,783.63 |
| Total Units Sold | 38,654 |
| Total Gross Profit | $93,442.80 |
| Profit Margin | 65.91% |
| Total Orders | 8,549 |

**SQL KPI Summary**

| KPI | Value |
|---|---:|
| Total Records | 9,994 |
| Unique Products | 15 |
| Distinct Orders | 8,389 |
| Total Revenue | $138,830.34 |
| Total Units Sold | 37,873 |
| Total Gross Profit | $91,508.23 |

*Note: Excel and SQL KPI results are reported separately because their record counts and values differ.*

## Business Findings
The analysis covered the following business areas:
- **Sales Performance:** Revenue, units sold, gross profit, and profit margin.
- **Product Performance:** Product-wise sales and profitability.
- **Regional Performance:** Comparison of sales across geographical areas.
- **Factory Performance:** Factory-level revenue, gross profit, and units sold.
- **Shipping Performance:** Comparison of shipping modes using orders, sales, and gross profit.
- **Target Achievement:** Actual sales compared with assigned targets.

## Data Quality Limitations
1. Order dates range from 2021 to 2024, while shipping dates range from 2026 to 2030.
2. Shipping duration values are unreliable due to inconsistent date ranges; average delivery time was excluded.
3. Factory production quantities were unavailable, so units sold were used for factory analysis.
4. Excel and SQL KPI summaries have different record counts and values.
5. The original Excel dataset contained 10,194 records, while 9,994 records were successfully imported into MySQL, resulting in a 200-record difference.

## Business Recommendations
- Monitor revenue, gross profit, and profit margin regularly.
- Review product-wise performance and low-performing products.
- Use regional analysis to identify areas requiring attention.
- Monitor factory-level sales and profitability.
- Review shipping performance across shipping modes.
- Track actual sales against assigned targets.
- Use interactive dashboards for regular business reporting.
- Improve date consistency and shipping information quality.

## Project Deliverables

**Excel**
- Prepared sales dataset
- KPI calculations and business analysis
- Pivot Tables and summaries
- Charts and interactive dashboard

**SQL**
- MySQL database
- SQL analysis queries
- Product, regional, factory, shipping, and target analysis
- Four SQL business views

**Power BI**
- Data model and Power Query transformations
- DAX measures
- Five interactive dashboard pages

**Documentation**
- Project report
- Executive PowerPoint presentation
- Supporting screenshots and analysis outputs

## Skills Demonstrated
- Microsoft Excel
- MySQL and SQL
- Power BI
- Data Cleaning and Preparation
- KPI Analysis
- Data Modelling
- DAX
- Dashboard Development
- Business Intelligence
- Data Interpretation
- Business Reporting

## Conclusion
This project demonstrates how Microsoft Excel, MySQL, and Power BI can be used together to analyse retail sales and profitability data. The analysis provides a structured view of product, regional, factory, shipping, and target performance while documenting data quality limitations and business recommendations.
