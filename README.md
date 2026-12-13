# Restaurant Sales & Operations Analytics — Power BI

An MSc Big Data Analytics student project building a 5-page Power BI dashboard to analyze ~36,000 restaurant orders across 30 partner restaurants in 5 cities.

[![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/Analytics-DAX%20Measures-blue)](https://docs.microsoft.com/en-us/dax/)
[![Data Model](https://img.shields.io/badge/Data%20Model-Star%20Schema-green)](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)

![Sales Overview](./screenshots/page2_executive_overview.png)

---

## 1. The Problem
Managing ~36,000 raw restaurant orders across 30 partner locations, 200 members, and 5 cities makes it hard to answer basic business questions from spreadsheets alone:
- How are monthly and daily sales trending?
- Which hours of the day see peak lunch and dinner rushes?
- Which partner restaurants, cities, and dietary categories bring in the most revenue and commission?

**Goal:** Build an interactive Power BI report that turns raw order CSV tables into clear daily operational insights.

---

## 2. Approach & Methodology

### Data Cleaning & Star Schema Model
* Used **Power Query** to clean tables, fix data types, and prepare keys.
* Connected tables into a **Star Schema** in Power BI so visuals and filters work cleanly across pages:
  - **Fact Tables:** `orders` (order timestamp, status, customer ID, restaurant ID), `order_details` (order ID, meal ID, quantity)
  - **Dimension Tables:** `restaurants`, `members`, `meals`, `cities`, `meal_types` (Vegan, Cheese, Meat), `restaurant_types`, `serve_types` (Starter, Main, Dessert), and `Date`

### Sample DAX Measures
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

### Tools Used
* **Power BI Desktop:** Visual design, Star Schema relationships, and DAX measures.
* **Power Query:** Data cleaning and column preparation.

---

## 3. Results & Solution (5-Page Interactive Report)

### Key Insights
* **Peak Ordering Hours:** Orders spike during **Lunch (11 AM – 1 PM)** and **Dinner (7 PM – 9 PM)**, while afternoon hours (2 PM – 5 PM) are quiet.
* **Top Cities:** **Herzelia** and **Ramat Hasharon** make up over **50% of total orders**.
* **Popular Food Categories:** **Cheese** and **Vegan** menu items generate higher sales volume and revenue than traditional meat dishes (71K meals sold, average meal price $45.22).
* **Top Partner Restaurants:** A small group of high-volume restaurants drives most of the **$3.16M YTD Revenue** and **$242.8K Commission**.

### Dashboard Screenshots

#### 📊 Sales Overview
Shows YTD Revenue ($3.16M), Month-over-Month trends, order completion counts, cuisine breakdown, and hourly order rush periods.
![Sales Overview](./screenshots/page2_executive_overview.png)

#### 🏪 Restaurant Performance
Tracks individual partner performance, average revenue per restaurant, total commission ($242.8K), and top 10 earning restaurants.
![Restaurant Performance](./screenshots/page3_restaurant_performance.png)

#### 👥 Member & Customer Analytics
Breaks down order activity by city, member demographics, and weekly ordering frequency.
![Member Analytics](./screenshots/page4_member_analytics.png)

#### 🍽️ Menu & Product Mix
Analyzes total meals sold (71K), average price ($45.22), revenue by course (Starter, Main, Dessert), and dietary categories.
![Menu & Product Mix](./screenshots/page5_menu_product_mix.png)

#### 🏠 Home & Navigation Portal
Landing page with top-level KPI cards and navigation buttons to each report page.
![Home Page](./screenshots/page1_home.png)

---

## 4. How to Open the Project
1. Clone or download this repository:
   ```bash
   git clone https://github.com/Yeshwanth-Kumar-H/Restaurant-Analytics-PowerBI.git
   ```
2. Open `Restaurant Dashboard.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/).

---

## 5. Author
- **Name:** Yeshwanth Kumar H
- **Course:** MSc Big Data Analytics Student, St. Joseph's University, Bengaluru
- **GitHub:** [@Yeshwanth-Kumar-H](https://github.com/Yeshwanth-Kumar-H)
- **LinkedIn:** [Yeshwanth Kumar H](https://www.linkedin.com/in/yeshwanth-kumar-h/)
