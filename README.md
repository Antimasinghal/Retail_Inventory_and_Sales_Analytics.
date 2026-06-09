# Retail Inventory and Sales Analytics

## Project Overview

This project focuses on analyzing retail inventory and sales data using Microsoft Excel. The dataset contains 73,101 records across multiple stores, products, and categories. The objective was to understand sales patterns, inventory levels, demand forecasts, pricing competitiveness, promotional impact, and product performance through data analysis and visualization.

An interactive dashboard was developed using Pivot Tables, Pivot Charts, and Slicers to enable easy exploration of inventory and sales performance.

---

## Dataset Information

The dataset contains:

* Store ID
* Product ID
* Category
* Region
* Inventory Level
* Units Sold
* Demand Forecast
* Price
* Competitor Price
* Promotion Status
* Seasonality
* Weather Condition

**Total Records:** 73,101

---

## Project Objectives

* Analyze sales performance across multiple stores.
* Evaluate inventory levels against forecasted demand.
* Compare category-wise sales performance.
* Study the impact of promotions, weather conditions, and seasonality on sales.
* Compare company pricing with competitor pricing.
* Prioritize products using ABC Classification.
* Build an interactive dashboard for business reporting and analysis.

---

# Analysis Performed

## Store Performance Analysis

### Why was it performed?

To compare sales performance across different stores and identify demand variations.

### Result

The analysis revealed significant differences in sales performance across stores. Some stores consistently generated higher sales volumes, indicating stronger customer demand and product movement.

### Insight

Store-level analysis helps identify high-performing locations and understand demand distribution across the business.

---

## Inventory Health Analysis

### Why was it performed?

To compare inventory availability with forecasted demand.

### Formula Used

Inventory Coverage Ratio = Average Inventory Level ÷ Average Demand Forecast

### Result

Inventory coverage was relatively consistent across products. Since the ratio depends directly on demand forecasts, fluctuations in demand can significantly impact inventory availability and stock coverage.

### Insight

The analysis helps understand whether current inventory levels are aligned with expected demand.

---

## Category Analysis

### Why was it performed?

To identify product categories contributing the most to sales.

### Result

Sales contribution varied across categories. Certain categories consistently generated higher sales volumes, indicating stronger customer preference and demand.

### Insight

Category-level analysis highlights major revenue-contributing product groups.

---

## Seasonality Analysis

### Why was it performed?

To understand the influence of seasonal factors on sales.

### Result

Sales performance varied across seasons, indicating that customer demand changes throughout the year.

### Insight

Seasonality patterns help explain fluctuations in product demand.

---

## Weather Analysis

### Why was it performed?

To evaluate the relationship between weather conditions and sales performance.

### Result

Different weather conditions showed different sales levels, suggesting that weather may influence customer purchasing behavior.

### Insight

Weather can be considered a supporting factor when evaluating demand trends.

---

## Promotion Analysis

### Why was it performed?

To analyze the impact of promotional activities on product sales.

### Result

Products under promotion generally recorded higher sales compared to products without promotion. Promotional campaigns increased product visibility and encouraged customer purchases.

### Insight

The analysis demonstrates the positive effect of promotional activities on demand and sales performance.

---

## Competitor Pricing Analysis

### Why was it performed?

To compare company pricing against competitor pricing.

### Formula Used

Price Difference = Product Price − Competitor Price

### Result

Categories where products were priced lower than competitors generally showed comparatively stronger sales performance. Categories where competitors offered lower prices tended to exhibit relatively weaker sales.

### Insight

The analysis highlights the relationship between pricing competitiveness and customer purchasing decisions.

---

## ABC Analysis

### Why was it performed?

To identify and prioritize products based on their contribution to total sales.

### Process Followed

1. Product IDs were grouped together.
2. Total Units Sold was calculated for each Product ID.
3. Products were sorted in descending order based on Units Sold (highest to lowest).
4. Demand Percentage was calculated using:

Demand % = (Units Sold of Product ÷ Total Units Sold) × 100

5. Cumulative Demand Percentage was calculated.
6. Products were classified using the Pareto Principle (80/20 Rule):

* A Category → Cumulative Demand % ≤ 80%
* B Category → Cumulative Demand % > 80% and ≤ 95%
* C Category → Cumulative Demand % > 95%

### Priority Assignment

* A Category → High Priority Products
* B Category → Medium Priority Products
* C Category → Low Priority Products

### Result

ABC Analysis helped identify the products that contribute the most to overall sales. A-category products represented the highest sales-contributing products and accounted for the majority of business volume. B-category products contributed moderately, while C-category products represented the lowest sales contribution.

### Insight

The classification provides a structured method for understanding product importance and prioritizing products based on their contribution to overall sales performance.

---

# Dashboard Features

The dashboard was developed using:

* Pivot Tables
* Pivot Charts
* Slicers
* KPI Cards

### Key KPIs

* Total Sales
* Average Inventory Level
* Average Demand Forecast

### Interactive Filters

* Store ID
* Product ID
* Category
* Region
* Promotion Status
* Seasonality

### Dashboard Visualizations

* Store-wise Sales Analysis
* Category-wise Sales Analysis
* Inventory Health Analysis
* Promotion Analysis
* Competitor Pricing Analysis
* ABC Classification Analysis

---

# Challenges Faced

### Handling Large Data

Managing and analyzing a dataset containing more than 73,000 records required efficient data organization and structured analysis.

### Pivot Table and Slicer Integration

Initially, different analyses were created from separate Pivot Table sources. Later, it was discovered that slicers only function properly when Pivot Tables share the same source and Pivot Cache.

To resolve this issue, Pivot Tables were recreated using a common source table so that all dashboard elements could be controlled through shared slicers.

### Dashboard Design and Interactivity

Several dashboard layouts, chart combinations, and KPI structures were tested before finalizing an interactive and user-friendly dashboard.

### ABC Classification Integration

Integrating ABC Classification into the dashboard required lookup-based mapping and restructuring of analysis sheets to ensure compatibility with Pivot Tables and slicers.

---

# Key Learnings

* Excel Data Analysis
* Pivot Tables and Pivot Charts
* Interactive Dashboard Development
* Inventory and Sales Analytics
* ABC Classification
* Business Data Visualization
* Data-Driven Decision Support

---

# Conclusion

This project demonstrates how Excel can be used to analyze retail inventory and sales performance across multiple business dimensions. Through store analysis, inventory monitoring, category performance evaluation, promotion analysis, competitor pricing comparison, weather and seasonality analysis, and ABC Classification, meaningful business insights were generated and presented through an interactive dashboard.

The project focused on descriptive analytics and visualization, helping transform raw retail data into actionable business insights.
