# Swiggy Sales Analysis Dashboard (Excel)

An interactive Excel dashboard built to analyze Swiggy food-order sales,
customer ratings, order volumes, and geographic performance. The project
uses PivotTables, PivotCharts, slicers, KPI cards, and a map
visualization to turn raw order data into business insights.

## Project Overview

The objective of this project is to understand sales performance across
time periods, food types, states, cities, and restaurants. The dashboard
allows users to filter the analysis by **Month**, **Category**,
**Restaurant Name**, and **State**.

## Business Requirements

### Key Performance Indicators (KPIs)

The dashboard tracks the following business KPIs:

  ------------------------------------------------------------------------
  KPI                               Dashboard result Meaning
  --------------------- ---------------------------- ---------------------
  Total Sales                            **₹53.01M** Total revenue
                                                     generated from food
                                                     orders

  Average Rating                            **4.34** Average customer
                                                     rating

  Average Order Value                    **₹268.51** Average revenue per
  (AOV)                                              order

  Rating Count                             **5.59M** Total rating count
                                                     shown in the
                                                     dataset/dashboard

  Total Orders                           **197.43K** Number of food orders
                                                     represented in the
                                                     analysis
  ------------------------------------------------------------------------

*The figures above are transcribed from the supplied project
screenshots. The dashboard's displayed labels and aggregations are
retained.*

## Dataset Overview

The workbook contains a **Swiggy Data** sheet used as the source for the
analysis, along with separate **Analysis** and **Dashboard** sheets.

The fields and dimensions visible in the analysis include:

-   **Price (INR):** order/dish price used to calculate sales.
-   **Rating:** customer rating used for average-rating analysis.
-   **Rating Count:** rating-count measure aggregated in the KPI
    section.
-   **Dish Name:** dish identifier/name used in the order-count
    aggregation.
-   **Order Date / Month:** date information used for monthly and
    quarterly trends.
-   **Day:** day-of-week grouping used for daily sales analysis.
-   **Food Type:** Veg and Non-Veg classification.
-   **State:** state-level sales analysis and map.
-   **City:** city-level sales comparison.
-   **Restaurant Name:** restaurant-level filtering.
-   **Category:** category-level filtering.

**Data note:** The screenshots do not show the complete raw dataset, its
source URL, exact row count, date coverage, or a full column dictionary.
Add those details after checking the original data file; they are
intentionally not assumed here. The dashboard reports **197.43K total
orders**.

## Dashboard Analysis and Visualizations

### 1. Monthly Sales Trend

A line chart compares total sales month by month. The Analysis sheet
screenshot displays January to August, while the dashboard month slicer
lists January to December.

### 2. Daily Sales Trend

A column chart compares sales across the seven days of the week:

  Day            Sales
  ----------- --------
  Monday        ₹7.45M
  Tuesday       ₹7.36M
  Wednesday     ₹7.54M
  Thursday      ₹7.66M
  Friday        ₹7.58M
  Saturday      ₹7.78M
  Sunday        ₹7.64M

**Observation:** Saturday has the highest displayed daily sales
(₹7.78M), while Tuesday has the lowest (₹7.36M).

### 3. Sales by Food Type

A doughnut chart compares Veg and Non-Veg sales.

  Food type      Sales   Share
  ----------- -------- -------
  Veg           ₹34.6M     65%
  Non-Veg       ₹18.4M     35%

**Observation:** Veg orders contribute the larger share of sales in this
dashboard.

### 4. Quarterly Performance

  Quarter      Sales   Orders   Average rating
  --------- -------- -------- ----------------
  Q1          ₹19.7M    73.1K              4.3
  Q2          ₹19.9M    74.2K              4.3
  Q3          ₹13.4M    50.2K              4.3

**Observation:** Q2 has the highest displayed sales and order volume
among the three quarters shown. Q3 is lower in the displayed results.
The screenshots show Q1--Q3; no Q4 result is included in this quarterly
summary.

### 5. State-wise Sales Analysis

A state summary and India map visualize how sales are distributed across
states. The displayed state values include:

  State             Sales (approx.)
  --------------- -----------------
  Karnataka                   ₹5.5M
  Maharashtra                 ₹3.0M
  Telangana                   ₹3.0M
  Uttar Pradesh               ₹3.1M
  Delhi                       ₹2.8M
  Gujarat                     ₹2.8M
  West Bengal                 ₹2.7M
  Tamil Nadu                  ₹2.6M

**Observation:** Karnataka has the highest state sales visible in the
state summary (approximately ₹5.5M).

### 6. Top 5 Cities by Sales

  City          Sales (approx.)
  ----------- -----------------
  Bengaluru               ₹5.5M
  Lucknow                 ₹3.1M
  Hyderabad               ₹3.0M
  Mumbai                  ₹3.0M
  New Delhi               ₹2.8M

**Observation:** Bengaluru leads the displayed top-five city ranking.

### 7. Weekly Sales Trend

A column chart displays sales across week numbers 1--36 in the supplied
dashboard screenshot. It helps compare weekly fluctuations and identify
higher- and lower-performing weeks.

## Interactive Dashboard Filters

The dashboard includes slicers for:

-   **Month**
-   **Category**
-   **Restaurant Name**
-   **State**

These filters allow users to explore the KPIs and visualizations for
selected segments instead of viewing only the overall results.

## Excel Features Used

-   Data analysis using PivotTables
-   PivotCharts for trend and category comparisons
-   Slicers for interactive filtering
-   KPI summary cards
-   Conditional formatting in the quarterly summary
-   Map chart for state-wise sales visualization
-   Number formatting for currency, ratings, and order counts

## Key Business Insights

1.  The dashboard reports total sales of **₹53.01M** from **197.43K
    orders**.
2.  The average order value is **₹268.51**, and the average customer
    rating is **4.34**.
3.  Veg food contributes **65% (₹34.6M)** of sales, compared with **35%
    (₹18.4M)** from Non-Veg food.
4.  **Q2** records the highest sales (**₹19.9M**) and orders (**74.2K**)
    among Q1--Q3 shown.
5.  **Saturday** has the highest daily sales shown (**₹7.78M**).
6.  **Karnataka** is the leading state in the displayed state summary,
    at approximately **₹5.5M**.
7.  **Bengaluru** is the top city in the displayed top-five city
    comparison, at approximately **₹5.5M**.

## Project Structure

``` text
Swiggy-Sales-Analysis/
│
├── Swiggy Sales Analysis.xlsx
└── README.md
```

## Project Outcome

This project demonstrates how Excel can be used to organize food-order
data, calculate business KPIs, build interactive dashboards, and
communicate sales trends through visual analysis.

------------------------------------------------------------------------

**Project:** Swiggy Sales Analysis Dashboard\
**Tool:** Microsoft Excel\
**Focus:** Sales Analysis \| KPI Tracking \| PivotTables \| PivotCharts
\| Interactive Dashboard

