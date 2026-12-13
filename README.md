# Restaurant Sales & Operations Analytics — Power BI

An interactive multi-page Power BI dashboard analyzing sales, order fulfillment, customer demographics, and menu trends across 30 partner restaurants in 5 cities.

[![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/Analytics-DAX%20Measures-blue)](https://docs.microsoft.com/en-us/dax/)
[![Data Model](https://img.shields.io/badge/Architecture-Star%20Schema-green)](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)

![Executive Overview](./screenshots/page2_executive_overview.png)

---

## 1. Project Overview

I built this student project to practice an end-to-end Business Intelligence workflow in Power BI — cleaning raw tables in Power Query, connecting them in a Star Schema, writing DAX calculations, and creating a multi-page report.

The dataset contains ~36,000 orders across 7 months from 30 partner restaurants and 200 members in 5 cities. The dashboard helps answer everyday business questions:
- How do monthly and daily sales trend over time?
- Which hours of the day are busiest for orders?
- Which restaurants and cuisines bring in the most revenue and commission?
- How are customers spread across cities and loyalty tiers?
- Which menu items and food categories (Vegan, Meat, Cheese) sell best?

---

## 2. Dashboard Pages

### 📊 Sales Overview
Shows top KPIs like YTD Revenue ($3.16M), Month-over-Month change, completed orders, revenue by cuisine, and an hourly order chart highlighting lunch and dinner rush hours.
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

- **Top Cities by Orders:**
  - **Herzelia** and **Ramat Hasharon** together account for over **50% of all orders**, making them the busiest delivery cities.

- **Menu & Dietary Preferences:**
  - **Cheese** and **Vegan** menu items bring in the highest order volume and revenue.

- **Top Partner Restaurants:**
  - A small group of popular partner restaurants brings in most of the total revenue and commission.

---

## 4. Data Modeling (Star Schema)

I organized the tables into a **Star Schema** in Power BI so filters and visuals work cleanly together:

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

- **Power BI Desktop:** Designing visuals, connecting tables, and writing DAX measures.
- **Power Query:** Cleaning data, setting column types, and preparing tables.
- **Star Schema Design:** Connecting fact and dimension tables with 1-to-many relationships.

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

- **Name:** Yeshwanth Kumar H
- **Course:** MSc Big Data Analytics Student, St. Joseph's University, Bengaluru
- **GitHub:** [@Yeshwanth-Kumar-H](https://github.com/Yeshwanth-Kumar-H)
- **LinkedIn:** [Yeshwanth Kumar H](https://www.linkedin.com/in/yeshwanth-kumar-h/)
