# Flipkart Sales Analysis Power BI Project

An end-to-end Microsoft Power BI project analyzing Amazon sales performance, product movement, and customer satisfaction metrics[cite: 1, 2].
## Raw Data import and Structuring Data using Power Querry
* **Dataset Import Source**: Importing the Excel File of Raw Sales Data present in the same Repository : import using Power BI Desktop "Get Data" Tab through .xslsx file
* **Structuring Data**: First Transform the Data using Power Querry then Split into Multiple Dimension and Fact Table for Imporving the efficiency of the Data model
* **DateTime Table**: Make a seperate DateTime Calender Table having Muiltiple Columns of DateTime Aspect using builtin Power Calender Function

## Problem Statement

### KPI Requirements: using Dax Measure Calculation
* **YTD Sales**: Monitor year-to-date sales to gauge overall revenue performance over time.
* **QTD Sales**: Track quarterly sales figures to identify sales trends and fluctuations.
* **YTD Products Sold**: Analyze the total number of products sold throughout the year to understand product movement.
* **YTD Reviews**: Keep tabs on year-to-date product reviews to assess customer feedback and satisfaction[cite: 2].

### Charts & Visualization Requirements
* **YTD Sales by Month (Line Chart)**: Visualize sales trends over time on a monthly basis to identify seasonal patterns and growth trends.
* **YTD Sales by Week (Column Chart)**: Display sales data on a weekly basis to pinpoint shorter-term fluctuations and performance insights.
* **Top 5 Product Sales bt Cities/Region (Tree Map)**: Display sales data Cities basis to focus the Region wise Sales Growth for pridicting the demand in Particular Area.
* **Top 5 Product Category by YTD Sales(Matrices)**: Utilize a text visualization to provide a high-level overview of sales across different product categories.
* **Top 5 Products by YTD Sales (Bar Chart)**: Highlight top-performing products based on year-to-date sales to focus on key revenue generators.
* **Top 5 Products by YTD Reviews (Bar Chart)**: Identify top-rated products by year-to-date reviews to understand customer preferences