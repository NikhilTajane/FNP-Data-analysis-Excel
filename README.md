# FNP-Data-analysis-Excel
# FNP (Ferns N Petals) — Sales & Delivery Performance Analysis

I built this Excel project to analyze 2023 sales, customer spending, and delivery performance for **Ferns N Petals (FNP)**. My goal was to combine separate raw CSV files (`customers.csv`, `orders.csv`, and `products.csv`) into one clean workbook and build an interactive dashboard that highlights peak gifting seasons, top-selling categories, and delivery turnaround times.

---

## What I Wanted to Answer

While working through this dataset, I focused on a few key business questions:
- How much total revenue, order volume, and average spending did the business generate in 2023?
- Which occasions and product categories drive the most revenue?
- How do monthly sales shift around major festivals and gifting events?
- Which cities place the highest-value orders?
- How long does delivery typically take from order placement to doorstep?

---

## Dashboard Preview
---

## Key Metrics (2023)

| Metric | Value |
| :--- | :--- |
| **Total Revenue** | ₹3,520,984 (~₹3.52M) |
| **Total Orders** | 1,000 |
| **Total Customers** | 100 |
| **Total Products** | 70 |
| **Total Units Sold** | 3,045 |
| **Average Order Value (AOV)** | ₹3,521 |
| **Average Delivery Time** | 5.53 days |

---

## Key Insights from the Data

- **Top occasions:** **Anniversary** (`₹674.6K`) and **Raksha Bandhan** (`₹631.6K`) generated the highest revenue, followed by **All Occasions** (`₹586.2K`) and **Holi** (`₹574.7K`).
- **Leading product categories:** **Colors** led all categories at `₹1.01M`, followed closely by **Soft Toys** (`₹740.8K`) and **Sweets** (`₹733.8K`). **Plants** (`₹212.3K`) and **Mugs** (`₹201.2K`) had the lowest revenue share.
- **Strong seasonality:** Sales spiked sharply in **August** (`₹737.4K`, Raksha Bandhan) and **February** (`₹704.5K`, Valentine's Day), with secondary peaks in **March** (`₹511.8K`, Holi) and **November** (`₹449.2K`, Diwali). **January** was the slowest month (`₹95.5K`).
- **Top cities by revenue:** **Ghaziabad** (`₹37.8K`), **Bhilai** (`₹36.1K`), **Hazaribagh** (`₹34.2K`), **Vijayanagaram** (`₹32.9K`), and **Bareilly** (`₹30.6K`) ranked at the top.
- **Delivery turnaround:** Orders took an average of **5.53 days** from order date to delivery date—an area where faster fulfillment during peak festival months could help customer satisfaction.

---

## Workbook Structure & Tools

- **Tools used:** Microsoft Excel, Power Query, Pivot Tables, Formulas, Interactive Charts & Slicers
- **Sheets inside `Data Analysis of FNP.xlsx`:**
  - `FNP_Dataset` — Source file metadata (`customers.csv`, `orders.csv`, `products.csv`).
  - `Customers` — Customer details (`Customer_ID`, `Name`, `City`, `Contact_Number`, `Email`, `Gender`, `Address`).
  - `Products` — Product catalog (`Product_ID`, `Product_Name`, `Category`, `Price (INR)`, `Occasion`).
  - `Orders` — Cleaned transaction table (`1,000` orders) with engineered columns for `Revenue`, `Month Name`, `Day name (Order Date)`, `Hour(Order_time)`, `Hour (Delivery time)`, and `dif_order & delivery`.
  - `Pivot Table` — Summary tables and KPI calculations powering the dashboard.
  - `Dashboard` — Interactive visual summary of revenue, occasions, categories, and delivery trends.

