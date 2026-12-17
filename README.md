# 🛍️ Myntra Sales & Product Analysis Dashboard (Power BI)

> A 2-page Power BI dashboard built on a Myntra e-commerce dataset of 180,000 orders and 2,500 products. It covers a sales overview and a product analysis, using Power Query cleaning, a star-style data model, DAX measures and interactive visuals.

---

## 🎥 Project Experience Video

▶️ **[Click here to watch the project video](https://drive.google.com/file/d/1qZ2p1djuHTjOm9_oWJbp08rW0-mZzqQg/view?usp=sharing)**

In this video I explain both pages, show the data cleaning in Power Query, the data model and the DAX measures, and share what I learned.

---

## 📌 Project Overview

An online fashion store collects a lot of order data, but raw files do not tell a story. Questions like "Which city tier gives the most orders?", "Which brand earns the most revenue?" or "Which products sell best?" need one connected view.

**Myntra Sales & Product Analysis Dashboard** is a Power BI project with two connected report pages. The orders file and the product catalog are cleaned in Power Query and loaded into a related model. Every KPI, chart and table is driven by DAX measures, so all visuals update together when a slicer is changed.

The project includes:

- 🧹 Data cleaning in Power Query (dirty brand names, 3 date formats, data types)
- 🧱 Data model with a Date table, Catalog, Inventory and Orders tables
- 🧮 DAX measures (orders, revenue, products, inventory, previous-month comparison)
- 🎛️ 3 slicers (Brand, Category, City Tier) that filter the whole page
- 📊 Donut, column, bar, area and table visuals
- 🧭 Page navigation buttons, a "Back to Page 1" button and a dark navy and purple design

---

## 🎯 Objectives

1. Load the orders and product catalog files and clean them in Power Query.
2. Fix the dirty `Brand_Name` column so there are exactly 10 brands.
3. Convert the `Order_Date` column (3 different formats) into one Date type.
4. Convert the size columns (XS to XL) into rows to analyse inventory by size.
5. Build a Date table and connect all tables with relationships.
6. Write DAX measures for orders, revenue, products and inventory.
7. Compare April 2025 with March 2025 in the KPI cards.
8. Design two dashboard pages that follow the given sample layout.
9. Add slicers, navigation buttons and a consistent colour theme.
10. Document the assumptions and limitations of the data.

---

## 🗂️ Data Model and Data

### Files and tables

| Source file | Used | Table in Power BI | Purpose |
|-------------|------|-------------------|---------|
| `myntra_orders_master.csv` | ✅ Yes | **Orders** | 180,000 orders with brand, category, city tier, status and revenue |
| `myntra_product_catalog.csv` | ✅ Yes | **Catalog** | 2,500 products with price, season and size stock |
| (made from Catalog) | ✅ Yes | **Inventory** | SKU, Size and Stock (XS, S, M, L, XL turned into rows) |
| (made in DAX) | ✅ Yes | **Date** | Calendar from 01-Jan-2023 to 31-May-2025 |
| `myntra_summer_orders.csv`, `myntra_winter_orders.csv`, `myntra_festive_orders.csv` | ❌ No | – | Copies of parts of the master file, with repeated Order IDs. Using them would double count orders. |
| `myntra_web_catalog.csv` | ❌ No | – | Only rating and review count. The sample dashboard does not use them. |

### Data size

| Item | Count |
|------|-------|
| Orders | 180,000 |
| Products (SKU) | 2,500 |
| Brands | 10 |
| Categories | 13 |
| City tiers | 3 |
| Order statuses | 4 (Delivered, Shipped, Returned, Cancelled) |
| Sizes | 5 (XS, S, M, L, XL) |
| Order dates | 01-Jan-2023 to 01-May-2025 |

### Relationships

```
Date[Date]      1 ─► *  Orders[Order_Date]
Catalog[SKU]    1 ─► *  Orders[SKU]
Catalog[SKU]    1 ─► *  Inventory[SKU]
```

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| 📊 Power BI Desktop | Model, DAX and report design |
| 🧹 Power Query | Loading and cleaning the CSV data |
| 🧮 DAX | Measures, calculated columns and the Date table |
| ☁️ Google Drive | Storing the project video |
| 🐙 GitHub | Hosting the project |

---

## 🧹 Data Cleaning Steps (Power Query)

| # | Step | What I did |
|---|------|-----------|
| 1 | Brand names | Used **Trim** and **Capitalize Each Word** on `Brand_Name`. Then replaced `Hrx` with `HRX` and `Us Polo` with `US Polo`. Result: **10 clean brands** (Adidas, Campus, H&M, HRX, Levis, Nike, Puma, Roadster, US Polo, Zara). |
| 2 | Order dates | `Order_Date` had 3 formats: `2023-04-03`, `27-04-2023` and `04/27/2023`. I created a custom column that reads each format, changed it to Date type, removed the old column and renamed the new one. Result: **0 errors, 0 empty**, range 01-Jan-2023 to 01-May-2025. |
| 3 | Data types | `Delivered_Date` set to Date, `Quantity` to Whole number, and `Selling_Price`, `Gross_Merchandise_Value`, `Discount`, `Net_Revenue` to Decimal number. |
| 4 | Size columns | Made an **Inventory** table from Catalog, kept SKU, XS, S, M, L, XL and used **Unpivot Other Columns**. Renamed the new columns to `Size` and `Stock`. |
| 5 | Checks | Checked nulls and duplicate Order IDs (none), and the row counts: Orders 180,000 and Catalog 2,500. |

---

## 🧩 Calculated Column and Date Table

| Item | Table | Logic |
|------|-------|-------|
| `Date` table | Date | `CALENDAR(DATE(2023,1,1), DATE(2025,5,31))` with Year, Month Number, Month Name, Month Year and Year Month. Marked as a date table. `Month Year` is sorted by `Year Month`. |
| `Tier Legend` | Orders | Text such as `Tier 1  37.5%`, used as the donut legend so that the name and the percentage show together. |

---

## 🔍 Key DAX Measures

| Measure | Formula Used |
|---------|--------------|
| Total Orders | `=COUNTROWS(Orders)` |
| Total Revenue | `=SUM(Orders[Net_Revenue])` |
| Revenue Cr | `=DIVIDE([Total Revenue],10000000)` |
| Product Count | `=DISTINCTCOUNT(Catalog[SKU])` |
| Total Inventory | `=SUM(Inventory[Stock])` |
| Orders vs Prev % | April 2025 compared with March 2025 using `CALCULATE` and `DIVIDE` |
| Revenue vs Prev % | Same idea using `[Total Revenue]` |
| Orders vs Text / Revenue vs Text | Text such as `vs Mar-2025 ▼ 4.8%` with an up or down arrow |
| Orders vs Color / Revenue vs Color | Green `#409028` if the change is positive, red `#D32F2F` if negative |

**Previous-month cards** use `VAR` blocks:

```
Orders vs Prev % =
VAR Cur  = CALCULATE([Total Orders], 'Date'[Year Month] = 202504)
VAR Prev = CALCULATE([Total Orders], 'Date'[Year Month] = 202503)
RETURN DIVIDE(Cur - Prev, Prev)
```

---

## 📄 Dashboard Pages

### 1️⃣ Sales Overview (Page 1)

| Visual | Fields |
|--------|--------|
| 3 slicers | Brand, Category, City Tier (checkbox list with Select all) |
| KPI card | Total Orders, with `vs Mar-2025` change and a small area chart by month |
| KPI card | Total Revenue (₹ Cr), with `vs Mar-2025` change and a small area chart by month |
| Donut chart | Orders by City Tier (Tier 1 blue, Tier 2 orange, Tier 3 green) with percentage legend |
| Column chart | Orders by Category (13 categories, sorted high to low, data labels on) |
| Bar chart | Orders by Brand (10 brands, sorted high to low, data labels on) |

### 2️⃣ Product Analysis (Page 2)

| Visual | Fields |
|--------|--------|
| Donut chart + card | Product Distribution by Category, and Total Products |
| Column chart | Size-wise Inventory (XS, S, M, L, XL) |
| Bar chart | Brand Performance (revenue in ₹ Cr) |
| Column chart | City Tier Analysis (revenue in ₹ Cr) |
| Table | Top 10 Products by Revenue (Product Name, SKU, Brand, Category, Orders, Revenue ₹) |
| Donut chart + card | Order Status Distribution, and Total Orders |
| Button | "Back to Page 1" (page navigation) |

### 🎨 Design

- Canvas 1659 x 1106 with a dark navy left bar (`#0B1230`) and an indigo header (`#1B1A5C`).
- White rounded cards on a light grey background (`#F3F4F8`).
- Purple `#7020B8` for Total Orders and Page 2 titles, green `#409028` for Total Revenue, orange for the brand chart and blue `#1868C8` for the category chart.
- Left bar buttons: Page 1, Page 2 and Filters. Header shows the Myntra name, the page title and "Data as of: 01-May-2025".

---

## 🖼️ Screenshots

### Page 1: Sales Overview

![Sales Overview](Output/Page1_Sales_Overview.png)

### Page 2: Product Analysis

![Product Analysis](Output/Page2_Product_Analysis.png)

---

## 💡 Key Observations

- The dataset has **180,000 orders** and total revenue of about **₹ 118.90 Cr**, with all order statuses included.
- **Tier 2 cities** give half of all orders (50.0%), followed by Tier 1 (37.5%) and Tier 3 (12.6%).
- By revenue, Tier 2 leads with about **₹ 59.33 Cr**, then Tier 1 with ₹ 44.64 Cr and Tier 3 with ₹ 14.93 Cr.
- **Kids Wear** (about 24K orders) and **School Shoes** (about 22K) are the top categories.
- **Nike** has the most orders (about 19.6K) and also the highest brand revenue (about **₹ 13.32 Cr**). The 10 brands are close to each other, between ₹ 10.96 Cr and ₹ 13.32 Cr.
- Order status is spread almost evenly: Cancelled 25.05%, Shipped 25%, Returned 24.97% and Delivered 24.97%.
- Compared with March 2025, April 2025 shows **orders down 4.8%** and **revenue down 3.2%**.
- Size M has the highest stock (about 497K units) in the size-wise inventory.
- The top product by revenue is **School Shoes Product 25** (₹ 11,67,698.94).
- A slicer selection filters every visual on the page, so one click changes the whole story.

---

## ⚠️ Assumptions & Limitations

**Assumptions**

- The sample dashboard images were used as the layout reference, so the design and visuals follow them.
- Total Revenue includes **all order statuses** (Delivered, Shipped, Returned and Cancelled), because the sample does not say otherwise.
- The summer, winter and festive order files were not loaded, because they are parts of the master file and would double count orders.
- The "Data as of" text in the header is fixed text: 01-May-2025 is the last order date in the data.

**Limitations**

- The sample dashboard shows "vs Apr-2025", but May 2025 has only 225 orders (an incomplete month). So I compared **April 2025 with March 2025**, and the card shows a fall because the real data fell.
- The data has no "Pending" status and no "XXL" size, so those items from the sample are not in the dashboard.
- The sample has 6 categories and 7 brands. This data has **13 categories and 10 brands**, so the charts have more bars than the sample.
- One product name can belong to more than one SKU, so the Top 10 table is built on SKU and shows the SKU column too.
- The size order in the Size-wise Inventory chart is L, M, S, XL, XS (alphabetical), not XS to XL.
- The numbers are different from the sample dashboard because the dataset is different (180,000 orders vs 48,562).
- Power BI Desktop is needed to open the `.pbix` file.

---

## 📁 Project Structure

```
Myntra-PowerBI-Dashboard/
│
├── 📄 PR2_Myntra.pbix                  → Power BI report (2 pages)
├── 📂 data/                            → Source CSV files
│     ├── myntra_orders_master.csv
│     └── myntra_product_catalog.csv
├── 📂 Output/                          → Screenshots of both pages
│     ├── Page1_Sales_Overview.png
│     └── Page2_Product_Analysis.png
└── 📄 README.md                        → Project documentation
```

---

## ▶️ How to Open the Project

1. Download or clone the repository.
2. Install **Power BI Desktop** (free).
3. Open `PR2_Myntra.pbix`.
4. If the data path breaks, go to **Home → Transform data → Data source settings** and point to the `data/` folder.
5. Use the left bar buttons (Ctrl + click in Desktop) to move between pages.
6. Use the Brand, Category and City Tier slicers to filter the Sales Overview page.

---

## 📚 What I Learned

- How to clean dirty text and mixed date formats in Power Query.
- How to unpivot columns to turn size columns into rows.
- How to build a Date table and connect tables with one-to-many relationships.
- How `CALCULATE`, `VAR` and `DIVIDE` help in a month-to-month comparison.
- How slicers, cross-filtering and page navigation make a dashboard interactive.
- How to explain gaps in the data honestly instead of hiding them.

One main lesson: **a good dashboard starts with clean data and a correct model, then every chart answers a real question.**

---

## 📌 Conclusion

This project shows how raw order files can become a clear, interactive story. It covers the full flow:

**Load Data → Clean → Model → Write DAX → Visualise → Add Interactions → Summarise**

---

## 👨‍💻 Author

**Shyam Rajgor**

Power BI Learner

Currently learning Power BI, Excel and Google Sheets and building practical skills through hands-on projects.

---

## 🙏 Acknowledgement

This project was created for learning purposes, using the provided Myntra dataset and sample dashboard designs.

---

## ⭐ Project Summary

| | |
|---|---|
| **Project** | Myntra Sales & Product Analysis Dashboard |
| **Author** | Shyam Rajgor |
| **Tool** | Power BI Desktop |
| **Report Pages** | 2 |
| **Data Tables** | 4 (Orders, Catalog, Inventory, Date) |
| **Orders Analysed** | 180,000 |
| **Topics** | Power Query • Unpivot • Date Table • DAX • Slicers • Donut • Bar & Column Charts • Navigation |
| **Video** | [Watch the project video](https://drive.google.com/file/d/1qZ2p1djuHTjOm9_oWJbp08rW0-mZzqQg/view?usp=sharing) |

*Thank you for reviewing my project.*
