![Dashboard](screenshots/dashboard.png) and ![Dashboard 2](screenshots/dashboard2.png).# Blinkit Sales Analysis

**Student:** Pradeepa Venkatachalam | **Tool used:** Python (Google Colab — Pandas, NumPy, Matplotlib, Seaborn)

## 1. Project overview
This project analyzes Blinkit grocery sales, product performance, customer ratings, and outlet characteristics across 8,523 records. It helps retail and operations teams understand which product categories, fat-content segments, outlet sizes, and city tiers drive revenue so they can optimize inventory and store expansion.

## 2. Dataset
- **Rows and columns:** 8,523 records across 12 columns (`Item Fat Content`, `Item Identifier`, `Item Type`, `Outlet Establishment Year`, `Outlet Identifier`, `Outlet Location Type`, `Outlet Size`, `Outlet Type`, `Item Visibility`, `Item Weight`, `Sales`, and `Rating`), covering 1,559 unique items.
- **Time span:** Outlet establishment years range from 2011 to 2022.
- **Analysis coverage:** Overall KPI summary (total sales, average sales, number of items, average rating), sales by fat content, item type performance, outlet size and location tier breakdown, outlet type comparison, and sales trend by outlet establishment year.

## 3. Data preparation
- **Checks done:** Checked for missing values (0 nulls in 11 columns; 1,463 missing values in `Item Weight`), duplicate rows (0 duplicates), and inconsistent categorical labels.
- **Data cleaning:** Standardized inconsistent `Item Fat Content` labels (`LF` and `low fat` mapped to `Low Fat`; `reg` mapped to `Regular`) so all items fall cleanly into `Low Fat` (5,517 records) and `Regular` (3,006 records).
- **How missing values were treated:** Kept all 8,523 records intact for sales, rating, and outlet-level aggregations since `Sales`, `Rating`, and outlet attributes have zero missing values.

## 4. KPI definitions
- **Total Sales** = Sum of `Sales` across all records (`$1,201,681.49` / `1.20M` overall)
- **Average Sales** = `Total Sales / Number of Items` (`$140.99` per item record)
- **Number of Items** = Count of item records (`8,523` records across `1,559` unique item IDs)
- **Average Rating** = Mean of `Rating` across all records (`3.97` out of 5.0)

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png) and ![Dashboard 2](screenshots/dashboard2.png).

## 6. Key findings
1. **Low Fat products dominate total revenue:** `Low Fat` items generated `$776,319.69` (`64.60%` of total sales across 5,517 records), while `Regular` items generated `$425,361.80` (`35.40%` across 3,006 records), with both segments averaging a `3.97` rating.
2. **Fruits & Vegetables and Snack Foods lead category sales:** `Fruits and Vegetables` (`$178,124.08` / `14.82%`) and `Snack Foods` (`$175,433.92` / `14.60%`) are the top two categories, followed by `Household` (`$135,976.53` / `11.32%`), `Frozen Foods` (`$118,558.88` / `9.87%`), and `Dairy` (`$101,276.46` / `8.43%`). Together, the top 5 categories account for `59.04%` of total sales.
3. **Supermarket Type1 and Medium-sized outlets drive the bulk of sales:** `Supermarket Type1` accounts for `65.54%` of total sales (`$787,549.89`), far ahead of `Grocery Store` (`12.64%`), `Supermarket Type2` (`10.94%`), and `Supermarket Type3` (`10.88%`). By size, `Medium` outlets lead with `42.27%` (`$507,895.74`), followed by `Small` (`37.01%`) and `High` (`20.72%`).
4. **Tier 3 locations generate the highest total sales:** `Tier 3` outlets lead with `$472,133.03` (`39.29%` of total sales), followed by `Tier 2` (`$393,150.65` / `32.72%`) and `Tier 1` (`$336,397.81` / `27