# Regional Sales Analysis — Tableau Project

An interactive Tableau dashboard that enables side-by-side comparison of sales
performance across any two regions using dynamic parameters and calculated filters.
Built using the Sample Superstore dataset.

---

## 📊 Dashboard Overview

The workbook allows users to select a **Primary Region** and a **Secondary Region**
from a dropdown and instantly compare key metrics across both — making it a
fully dynamic, reusable regional comparison tool.

---

## 🗂️ Workbook Structure

The workbook contains **10 sheets** organised into 4 analysis sections,
plus 1 final comparative dashboard:

### 1. Sales Performance Parameters
- Created two string parameters: `Primary region` and `Secondary region`
  (Allowable values: Central, East, South, West)
- Built calculated fields:
  - `Primary region filter` → `[Region] = [Primary region]`
  - `Secondary region filter` → `[Region] = [Secondary region]`
- **Sheet: Total sales – Primary** — `SUM(Sales)` filtered by primary region
- **Sheet: Total sales – Secondary** — `SUM(Sales)` filtered by secondary region

### 2. Average Sales and Order Statistics
- **Average sales per order – Primary** — `AGG(Average sales per order)`
  for the primary region (e.g. Central: $426.6)
- **Average sales per order – Secondary** — for the secondary region
  (e.g. South: $476.5)
- **Number of orders – Primary** — `CNTD(Order ID)` for primary region
  (e.g. Central: 1,175)
- **Number of orders – Secondary** — `CNTD(Order ID)` for secondary region
  (e.g. South: 822)

### 3. Customer and Product Analysis
- **Number of customers – Primary** — `CNTD(Customer ID)`
  (e.g. South: 512)
- **Number of customers – Secondary** — `CNTD(Customer ID)`
  (e.g. Central: 629)
- **Number of products – Primary** — `CNTD(Product Name)`
  (e.g. East: 1,415)
- **Number of products – Secondary** — `CNTD(Product Name)`
  (e.g. South: 1,042)

### 4. Comparative Dashboard
All 10 sheets assembled into a single side-by-side dashboard:

| Metric | Primary Region | Secondary Region |
|---|---|---|
| Total Sales | $501,239.89 | $501,240 |
| Avg Sales per Order | $426.6 | $426.6 |
| Number of Orders | 1,175 | 1,175 |
| Number of Customers | 629 | 629 |
| Number of Products | 1,295 | 1,042 |

> Values update dynamically when region parameters are changed.

---

## ✨ Key Tableau Features Used

- **Parameters** — String parameters with fixed list of region values
- **Calculated Fields** — Boolean filter expressions tied to parameters
- **Parameter Filters** — Applied to sheets via calculated field conditions
- **AGG() functions** — Custom average sales per order measure
- **CNTD()** — Distinct count for orders, customers, and products
- **Dashboard layout** — Tiled layout with Primary / Secondary region rows
- **Parameter controls** — Shown on dashboard for interactive filtering

---

## 🗃️ Data Source

**Sample - Superstore** (built-in Tableau dataset)

Key fields used: Region, Sales, Order ID, Customer ID, Product Name,
Order Date, Ship Date, Segment, Sub-Category

---

## 🚀 How to Use

1. Open the workbook in Tableau Public or Tableau Desktop
2. Use the **Primary region** dropdown to select your first region
3. Use the **Secondary region** dropdown to select the comparison region
4. All charts on the dashboard update instantly

---

## 📌 Tools Used

- Tableau Public
- Sample Superstore dataset (built-in)
