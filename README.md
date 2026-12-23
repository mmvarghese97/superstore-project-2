# superstore-project-2
Superstore Performance: SQL Analysis and Power BI Dashboard

An end-to-end analysis of what drives revenue and profit at a superstore. I explored the data in PostgreSQL, then built an interactive Power BI dashboard. The data is the Sample Superstore practice dataset: 5,111 orders from 804 customers, with sample dates running from January 2023 to December 2026.

Tools: PostgreSQL, Power BI, DAX, Excel

Key findings
Revenue	Profit	Profit margin	Average order value
$2.33M	$292K	12.6%	$455
Heavy discounts lose money. Sales with no discount earn a 29.6% margin. Discounts above 20% and up to 40% lose 15.3%, and discounts above 40% lose 77.4%.
Furniture brings in revenue but little profit. It makes up 32% of revenue at a 2.6% margin, while Technology and Office Supplies both earn about 17%.
Tables are the biggest loss-maker, losing $17.8K on $208K of sales, with an average discount of 25.8%.
Some large states are unprofitable. Texas is the third-largest state by revenue but loses $25.7K. Ohio, Pennsylvania and Illinois also lose money.
Revenue is growing again. It dipped 4.3% in 2024, then grew 29.8% in 2025 and 21.4% in 2026.
Customers come back. 98.5% have ordered more than once.
Recommendations
Limit discounts to 20%, since sales above that level lose money overall.
Review pricing and discounts on Tables and Bookcases.
Look into discounting in Texas, Ohio, Pennsylvania and Illinois before investing in more sales there.
Dashboard pages
Page	What it shows
Revenue Report	Headline figures, sales and profit over time, profit by region and state map
Drivers	Profit by category and sub-category, and average discount against margin
Return Analysis	Return rate over time and by region, segment and category
Customer Analysis	Top customers, repeat customers and segment margins

The pages have slicers for filters such as year, category and state, and custom tooltips show the top sub-categories.

SQL skills used
Growth calculations with LAG
Window functions: RANK, SUM() OVER
Subqueries and common table expressions (CTEs)
Customer and discount grouping with CASE
Files
File	Description
sample_-_superstore.xlsx	Source data: orders, returns and regional managers
data_exploration.sql	SQL analysis queries, each with a comment stating the question
superstore.pbix	Power BI dashboard
How to run
Dashboard: download superstore.pbix and open it in Power BI Desktop.
SQL: import the Orders and Returns sheets into PostgreSQL 16 or later as orders and returns, with column names in lowercase and underscores (for example order_date), then run data_exploration.sql
