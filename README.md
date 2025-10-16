# Lion_Project

# Cider Category Performance Dashboard

# 1. Purpose
This Power BI report analyzes Cider sales performance across Grocery retailers over a 52-week period.

The report enables brand and category teams to explore performance across brands, banners, and time, identifying key trends, pricing insights, and opportunities for growth.

# 2. Data Sources
Source	Type	Description

Copy of Data and Insights Analyst Case Study - Cider.xlsx	Excel	Weekly cider sales data including Value, Volume, Units, Brand, and Banner details.

Date Table (auto-generated)	Calculated	Covers full 52-week period with fields for Year, Quarter, Month, and Week Number.

The model follows a Star Schema design for efficient querying and aggregation.

# 3. Tables

Fact_Sales – Transaction-level cider sales data.

Dim_Product - Product, Category, segment, Corporation, Brand, Sub-Brand, Country_of_origin, Packet_Type, Price, Type, Unit_Size

Dim_Date – Custom date table for time-based calculations.

Dim_Banner  – Lookup tables for hierarchical filtering.

# 4. Relationships

Dim_Date[Date] → Fact_Sales[Week]

Dim_Product[Product] → Fact_Sales[Product]

Dim_Banner[Banner] → Fact_Sales[Banner]

# 5.Key DAX Measures
Measure	Description

```Total Value = SUM(Fact_Sales[Value])	Total sales revenue```

```Total Volume = SUM(Fact_Sales[Volume])	Total litres sold```

```Total Units = SUM(Fact_Sales[Units])	Total units/packs sold```

```Price per Litre = DIVIDE([Total Value], [Total Volume])	Average selling price per litre```

```Price per Unit = DIVIDE([Total Value], [Total Units])	Average selling price per unit```

```YoY % Change = YoY Growth % = DIVIDE([Total Value] - [Total Value LY], [Total Value LY])```

# 6. Report Pages & Features
# Overview
KPIs: Total Value, Total Volume, Total Units, YoY Growth %.

Matrix: Brand × Parent Banner showing Value, Volume, Units, Price per Litre, Price per Unit.

Area Chart: Weekly Value trend.

Line Chart: Seasonality sale per category

Slicers: Brand and Year.

# Insights Summary
Cards summarizing key findings.

Recommendations for marketing focus or pricing strategies.

# 7. Interactivity
Slicers for Year and Brand.

Cross-filtering enabled across visuals.

Tooltips show additional metrics when hovering over visuals.

# 8. Performance Optimization
Used Star Schema for simplicity and speed.

DAX measures optimized (no row context).

Auto date/time disabled; custom date table used.

Data model size reduced via column removal and data type optimization.

# 9. Summary
The Lion_Case_Study_1 Power BI report provides an interactive, data-driven view of cider performance in the grocery channel.

It allows business users to:

Track key metrics over time

Compare performance across banners and brands

Evaluate pricing and promotional effectiveness

Identify seasonal trends and growth opportunities
