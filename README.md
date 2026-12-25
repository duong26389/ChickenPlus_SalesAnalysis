# Chicken Plus – Q1 2026 Sales Analysis (SQL + Power BI + Tableau Prep Builder)

Sales analysis for **Chicken Plus**, my own fried-chicken restaurant in Vietnam. It sells in-store (dine-in, takeaway) and through delivery apps (Be, Shopee, Grab, Xanh SM).
The project answers one main question: **where does the restaurant make its money, and what should it change?**

**Tools:** Tableau Prep Builder · SQL (Oracle) · Power BI (Power Query, DAX, data modelling) · Excel
**Data:**  5 raw exports (POS + 4 delivery apps) · 7,987 orders · 17,689 order lines · 110 menu items · 1 Jan – 31 Mar 2026 (simulated)

## About the data

The dataset is **simulated**, but it is modelled on real sales from my own restaurant, so it keeps the patterns of the real business while protecting real customer and financial data.

What comes from the real restaurant:

* The menu, prices, food costs and product structure
* The sales channels and the 25% delivery-app fee
* The vouchers and how their cost is shared between the shop and the apps
* Real operating patterns: lunch and dinner peaks, the Tết closure (14–23 Feb) and the March app promotion

Order-level records (times, baskets, payment methods) were generated to follow these patterns. The business questions and decisions are real ones I face as an owner.

\---
##  Data preparation: from 5 raw exports to one clean model
The POS and every delivery app export their own file, in their own format. Before any analysis, these files have to be cleaned and combined with the same format
### The raw files
| Source | File | 1 row = | Rows | Main problems |
|---|---|---|---:|---|
| POS (KiotViet) | `kiotviet_chitiet_hoadon_2026-01-03_1pos.xlsx` | 1 item in an invoice | 8,717 | invoice totals repeated on every item row; cancelled invoices |
| Be | `be_merchant_orders_Q1.xlsx` | 1 order | 2,577 | time in UTC; all items packed in one cell ("1 x A, 2 x B") |
| ShopeeFood | `shopeefood_orders_Q1.csv` | 1 item | 2,782 | 31 Jan downloaded twice, so some rows appear twice; item names in CAPITALS |
| GrabFood | `grabfood_transactions_Q1.csv` | 1 order | 712 | items packed in one cell ("A x1 \| B x2"); one item not on the menu |
| Xanh SM | `xanhsm_ngon_orders_Q1.xlsx` | 1 item | 579 | money stored as text ("84,000 đ"); orders during the Tết closure; names without accents |
| Menu | `menu_master.xlsx` | 1 menu item | 110 | reference prices and food costs |

The same dish is written in many ways across the files, for example Gà nửa con Xốt ngũ vị, Gà nửa con - Xốt ngũ vị, GA NUA CON SOT NGU VI. In total there are 543 different item names across the 5 sources for 110 real menu items.
### Flow 1 – one product list for all sources
A Tableau Prep flow collects every item name from every source, removes accents and meaningless differences (Sốt/Xốt, phomai/phô mai, extra spaces), and matches each name to the menu. Names that could not be matched automatically were mapped by hand. The output is `value_map.csv` (source, raw name → product_id), used by every source in Flow 2.
### Flow 2 – clean each source, then combine
Each source gets its own branch. Every branch ends with the same columns, so the branches can be stacked with a Union.
![Tableau Prep flow – overview](images/05_prep_flow_overview.png)

What each branch does:

| Source | Main steps |
|---|---|
| POS | keep completed invoices; one row per invoice for orders (invoice totals taken once, not summed); join value_map for product_id |
| Be | convert UTC to Vietnam time (+7h); split the item cell into rows (Split + Pivot); join value_map, then menu for the app price |
| ShopeeFood | number repeated rows (`ROW_NUMBER` by order, item, quantity); keep the first copy, send the extra copies to quarantine |
| GrabFood | split items; flag every order that has an item not on the menu (`FIXED` LOD); move the whole order to quarantine, not just the item |
| Xanh SM | turn "84,000 đ" into numbers; move orders placed during the Tết closure to quarantine |

#### Nothing is deleted silently.
Cancelled orders go to `silver_exclusions`, and suspicious orders go to `silver_quarantine` with a reason:

| Issue | Source | Orders | Gross sales |
|---|---|---:|---:|
| `duplicate_order` – same order downloaded twice | ShopeeFood | 13 | 2,733,6xx đ |
| `unmapped_item` – item not on the menu | GrabFood | 2 | 420,000 đ |
| `order_during_closure` – order while the shop was closed | Xanh SM | 2 | 381,600 đ |

#### Checks
Every branch was checked against control totals before the Union:
- Row counts at each step (e.g. Shopee 2,709 completed rows → 23 duplicate rows removed → 2,686 lines)
- Money: for each source, the sum of quantity × unit price on the item lines equals the gross sales on the orders
- No missing values in product_id, order time, channel or payment method
  
Final result by channel:

| Channel | Orders | Gross sales (đ) |
|---|---:|---:|
| Dine-in | 2,823 | 595,908,000 |
| Be | 2,495 | 465,580,800 |
| ShopeeFood | 1,444 | 276,573,600 |
| GrabFood | 685 | 128,640,000 |
| Xanh SM | 317 | 57,529,200 |
| Takeaway | 223 | 34,791,000 |
| **Total** | **7,987** | **1,559,022,600** |

These are the orders, lines and sales used in the SQL analysis and the Power BI report below.
<details>
<summary>Close-up of two branches</summary>
  
Be: split the item cell into rows, then match names and prices
![Be branch](images/06_prep_be_branch.png)

ShopeeFood: find rows downloaded twice, keep one copy, quarantine the rest
![Shopee branch](images/07_prep_shopee_branch.png)
</details>

## Business questions

1. How are sales and earnings trending, and what happened during Tết?
2. Which channels make the most money after app fees, discounts and food costs?
3. Which products sell best, and which are bought together?
4. Did the vouchers and the March app promotion pay off?
5. When do orders come in, and how should staff be planned?

\---

## Key insights

|Area|Insight|
|-|-|
|Overall|1.56B ₫ gross sales, 937M ₫ earnings (60.1% margin), 195K ₫ average order|
|Channels|In-store keeps \~72 ₫ of every 100 ₫ sold; delivery apps keep only \~52 ₫ because of the 25% app fee|
|Products|Coke or fries appear in all 7 top product pairs → a main + Coke/fries combo is an easy bundle|
|Vouchers|Voucher orders are 28K ₫ bigger but earn \~9K ₫ less per order (110K vs 119K ₫)|
|March promotion|App earnings rose **+50% vs January** while in-store stayed the same , so the promotion likely paid off even after discounts|
|Order timing|12:00 and 18:00 alone bring 38.6% of all orders; 14:00–17:00 is almost empty|

> Only one promotion month is available, so the March result is a strong signal, not proof.

\---

## Report pages

### 1\. Overview

Daily sales trend (with the Tết closure marked), monthly performance, sales by channel and earnings from every 100K ₫ sold.
![Overview](images/01_Overview.png)

### 2\. Channels \& products

From sales to earnings by channel, top products by revenue, and products ordered together.
![Channels and products](images/02_Channels_Products.png)

### 3\. Promotions

Voucher KPIs, a voucher performance table and a before/during comparison of the March app promotion, using in-store as the comparison group.
![Promotions](images/03_Promotions.png)

### 4\. Order patterns

Orders by weekday × hour (heatmap), orders by hour of day, daypart split and payment methods.
![Order patterns](images/04_order_patterns.png)

### Demo

![Demo](ChickenPlusAnalysis_Demo.gif)

\---

## SQL analysis

ChickenPlus\_Analysis.sql answers 10 questions with Oracle SQL, using window functions (`DENSE\\\_RANK`, `LAG`, `FIRST\\\_VALUE`, `SUM() OVER`), self-joins for market-basket analysis and nested subqueries.

|#|Question|Techniques|
|-|-|-|
|Q1–Q2|Revenue by month and channel|`GROUP BY`, `TO\\\_CHAR`|
|Q3|Top 3 food products per channel per month|`DENSE\\\_RANK() OVER (PARTITION BY …)`|
|Q4|Channel share of monthly revenue|`SUM(SUM()) OVER`|
|Q5|Channel with the highest AOV each month|ranking in a subquery|
|Q6|March promotion impact vs Feb and Jan|`LAG`, `FIRST\\\_VALUE`|
|Q7|Top 3 peak hours per channel|`COUNT(\\\*)` + `DENSE\\\_RANK`|
|Q8|Products bought together|self-join on `order\\\_id`|
|Q9|Discounts and platform fees per app|filtered aggregation|
|Q10|Profit margin per channel by month|derived ratio|

```

## How to open

* **Power BI:** download `ChickenPlusv02.pbix` and open it in Power BI
* **Quick view:** open `Power BI report.pdf`
* **SQL:** run the queries in Oracle

