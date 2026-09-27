# Restaurant Sales & Operations Analytics — Power BI

An interactive multi-page Power BI dashboard analyzing sales, order fulfillment, customer demographics, and menu trends across 30 partner restaurants in 5 cities.

[![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/Analytics-DAX%20Measures-blue)](https://docs.microsoft.com/en-us/dax/)
[![Data Model](https://img.shields.io/badge/Architecture-Star%20Schema-green)](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)

![Executive Overview](./screenshots/page2_executive_overview.png)

---

## 1. Project Overview

This project was built to practice end-to-end Business Intelligence workflow in Power BI — from data modeling and cleaning in Power Query to authoring custom DAX measures and designing an intuitive, multi-page analytical report.

The dataset contains ~36,000 orders spanning 7 months of operations across 30 partner restaurant venues and 200 registered members in 5 cities. The goal of the dashboard is to help management quickly answer practical operational questions:
- What are the monthly and daily revenue trends across the business?
- Which times of day experience peak order volumes?
- Which partner restaurants and cuisines drive the highest commission and revenue?
- How are customers distributed across cities and loyalty tiers?
- Which menu items and dietary categories (Vegan, Meat, Cheese) perform best?

---

## 2. Dashboard Pages

### 📊 Executive Overview
Displays top-level business health: YTD Revenue ($3.16M), Month-over-Month growth, order completion counts, revenue breakdown by restaurant cuisine, and an hourly order distribution chart identifying rush periods.
![Executive Overview](./screenshots/page2_executive_overview.png)

---

### 🏪 Restaurant Performance
Tracks individual partner venue performance, average revenue per restaurant, total commission income ($242.8K), and ranks the top 10 earning restaurants.
![Restaurant Performance](./screenshots/page3_restaurant_performance.png)

---

### 👥 Member & Customer Analytics
Breaks down order activity by customer city, explores member demographics by city and gender, and evaluates weekly ordering frequency.
![Member Analytics](./screenshots/page4_member_analytics.png)

---

### 🍽️ Menu & Product Mix
Analyzes total meals sold (71K), average price ($45.22), revenue by course (Starter, Main, Dessert), hot vs. cold items, and revenue contribution by dietary category.
![Menu & Product Mix](./screenshots/page5_menu_product_mix.png)

---

### 🏠 Home & Navigation Portal
Provides a clean landing page with high-level KPI cards and direct navigation buttons to jump across report sections.
![Home Page](./screenshots/page1_home.png)

---

## 3. Key Findings & Business Insights

- **Rush Hours (Peak Ordering Windows):**
  - Order volume spikes sharply during **Lunch (11 AM – 1 PM)** and **Dinner (7 PM – 9 PM)**.
  - The afternoon period (2 PM – 5 PM) experiences very low demand, presenting opportunities for off-peak promotions or optimizing kitchen shifts.

- **Geographic Demand Concentration:**
  - **Herzelia** and **Ramat Hasharon** account for more than **50% of all orders**, representing the primary delivery demand hubs.

- **Menu & Dietary Preferences:**
  - **Cheese** and **Vegan** menu items generate the highest total sales volume and revenue, outpacing traditional meat-based options.

- **Partner Performance Distribution:**
  - A small group of high-volume partner restaurants drives the majority of total platform revenue and commission income.

---

## 4. Data Modeling (Star Schema)

The underlying dataset was normalized into an efficient **Star Schema** in Power BI to ensure fast visual rendering and accurate filter propagation:

- **Fact Tables:**
  - `orders` (order timestamp, status, customer ID, restaurant ID)
  - `order_details` (order ID, meal ID, quantity)
- **Dimension Tables:**
  - `restaurants` (restaurant name, type, city, commission rate)
  - `members` (member name, city, gender, join date)
  - `meals` (meal name, price, dietary type, hot/cold)
  - `cities` (city name, region)
  - `meal_types` (dietary categories: Vegan, Cheese, Meat, etc.)
  - `restaurant_types` (cuisine categories: Italian, Fast Food, Indian, etc.)
  - `serve_types` (course categories: Starter, Main, Dessert)
  - `Date` (calendar dimension with month, quarter, day of week)

---

## 5. Sample DAX Measures

Key metrics were authored using explicit DAX calculations:

```dax
-- Total Revenue across all completed order items
Total Revenue = 
SUMX(
    order_details,
    order_details[quantity] * RELATED(meals[price])
)

-- Order Completion Rate
Order Completion Rate = 
DIVIDE(
    CALCULATE(COUNTROWS(orders), orders[status] = "Completed"),
    COUNTROWS(orders),
    0
)

-- Average Order Value (AOV)
Average Order Value = 
DIVIDE(
    [Total Revenue],
    [Completed Orders],
    0
)

-- Platform Commission Income
Platform Commission Income = 
SUMX(
    orders,
    [Order Revenue] * RELATED(restaurants[commission_rate])
)
```

---

## 6. Tools Used

- **Power BI Desktop:** Report design, data modeling, DAX measure creation.
- **Power Query:** Data cleaning, type casting, relationship preparation.
- **Star Schema Design:** 1-to-many relationship modeling and filter direction optimization.

---

## 7. How to Open the Project

1. Clone or download this repository:
   ```bash
   git clone https://github.com/Yeshwanth-Kumar-H/Restaurant-Analytics-PowerBI.git
   ```
2. Open `Restaurant Dashboard.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
3. All data models, relationships, and visuals will load ready to explore.

---

## 8. Author

- **Developer:** Yeshwanth Kumar H
- **Background:** Big Data Analytics Postgraduate Student, St. Joseph's University
- **GitHub:** [@Yeshwanth-Kumar-H](https://github.com/Yeshwanth-Kumar-H)
- **LinkedIn:** [Yeshwanth Kumar H](https://www.linkedin.com/in/yeshwanth-kumar-h/)
