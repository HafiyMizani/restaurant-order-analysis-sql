# Restaurant Order Analysis (MySQL)

End-to-end MySQL analysis of restaurant menu pricing, order trends, and high-spend customer behavior.

## Project Objective
To analyze a quarter's worth of restaurant order data to understand:
1. Which menu items are the most and least expensive across categories.
2. Order volume patterns, date ranges, and large-order frequencies.
3. Customer purchasing behavior, including top/bottom performing items and highest-spend orders.

## Dataset
The database (`restaurant_db`) consists of two main tables:
- **`menu_items`** (32 rows): Item ID, name, category, and price.
- **`order_details`** (12,234 rows): Order details ID, order ID, order date, order time, and item ID.

## SQL Skills Demonstrated
- Data Exploration (`SELECT`, `COUNT`, `MIN`, `MAX`, `AVG`)
- Filtering & Sorting (`WHERE`, `ORDER BY`, `LIMIT`, `IN`)
- Aggregation & Grouping (`GROUP BY`, `HAVING`)
- Table Joins (`LEFT JOIN`)

## Key Findings & Insights
- **Highest-Spend Order:** Order **#440** was the single most expensive order in the dataset at **$192.15**, consisting of 14 items—**8 of which (57%) were Italian dishes**.
- **Top 5 Highest-Spend Orders:** Orders `440`, `2075`, `1957`, `330`, and `2675` generated the highest revenue, with **Italian cuisine heavily dominating** high-spend orders (**26 items total**), followed by Asian (17), Mexican (16), and American (10).
- **Business Recommendation:** Since high-value customers consistently favor Italian dishes, the restaurant should **retain Italian items on the menu** and consider featuring Italian bundles or promotions to maximize average order value.

## Repository Files
- `01_explore_menu_items.sql` — Menu exploration, item counts, and category pricing.
- `02_explore_order_details.sql` — Date range, total orders/items, and orders with >12 items.
- `03_analyze_customer_behavior.sql` — Joined table analysis, top/bottom items, and top 5 spend orders.
