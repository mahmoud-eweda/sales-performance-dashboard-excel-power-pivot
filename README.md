# Sales Performance Dashboard: Excel, Power Query & Power Pivot

End-to-end sales analytics project built entirely in Excel. Raw order, customer and product data is cleaned with **Power Query**, modeled as a **star schema in Power Pivot** with DAX measures, summarized in **pivot tables**, and presented in an interactive, dark-themed **dashboard** with slicers.

The project is split into two workbooks: **`Orders.xlsx`** (Power Query: consolidation and cleaning) and **`PowerPivot.xlsx`** (data model, DAX, pivot tables and dashboard).

![Dashboard](images/dashboard.png)

> **Note:** On the monthly chart, the x-axis shows month numbers (1 = January ... 12 = December).

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Business Questions](#2-business-questions)
3. [Tools & Skills](#3-tools--skills)
4. [Repository Structure](#4-repository-structure)
5. [Dataset](#5-dataset)
6. [Workflow](#6-workflow)
7. [Stage 1: Data Cleaning (Power Query)](#7-stage-1-data-cleaning-power-query)
8. [Stage 2: Data Modeling (Power Pivot)](#8-stage-2-data-modeling-power-pivot)
9. [Stage 3: Pivot Tables](#9-stage-3-pivot-tables)
10. [Stage 4: Dashboard](#10-stage-4-dashboard)
11. [Key Insights](#11-key-insights)
12. [Recommendations](#12-recommendations)
13. [How to Use This Project](#13-how-to-use-this-project)
14. [Author & Contact](#14-author--contact)

---

## 1. Project Overview

The goal is to turn raw, messy order data into a decision-ready dashboard that tracks revenue, orders, customers and units across **5 regions**, **5 product categories** and **12 months of 2024**.

| KPI | Value |
|---|---|
| Total Sales | **$101,111,318.04** (about $101M) |
| Total Orders | **19,586** (about 19.6K) |
| Active Customers | **300** |
| Sold Units | **108,087** |
| Avg Revenue per Customer | **$337,037.73** |

## 2. Business Questions

- Which **product categories** and **individual products** generate the most revenue?
- Which **regions** perform best, in total and on average per month?
- How do **monthly sales** trend, and what is the **month-over-month (MoM) growth**?
- How are **orders and units sold** distributed across categories?
- How many **active customers** does each region have?
- Is revenue stable across **quarters**?

## 3. Tools & Skills

| Tool | Used for |
|---|---|
| **Power Query** (M language) | Combining the 12 monthly order files, cleaning, standardizing, building the date table (in `Orders.xlsx`) |
| **Power Pivot** (Data Model) | Star schema, relationships, DAX measures (in `PowerPivot.xlsx`) |
| **Excel PivotTables & PivotCharts** | Aggregation and visuals (in `PowerPivot.xlsx`) |
| **Slicers & Timeline** | Interactive filtering by quarter, region, category and date |
| **Dashboard design** | Layout, consistent color theme, KPI cards, chart selection |

## 4. Repository Structure

```
sales-performance-dashboard-excel-power-pivot/
├── README.md                 # Project documentation (this file)
├── DATA_DICTIONARY.md        # Column definitions and relationships for the data model
├── Orders.xlsx               # STAGE 1: Power Query workbook. Consolidates the 12 monthly
│                             #   Orders CSV files and holds the cleaning/transformation
│                             #   steps for Orders, Customers, Products and Date
├── PowerPivot.xlsx           # STAGES 2-4: Power Pivot data model (star schema), DAX
│                             #   measures, pivot tables and the interactive dashboard
├── power_query/
│   └── sales_dashboard_queries.txt # All applied steps (M code) for the 4 queries, in plain text
└── images/
    ├── dashboard.png         # Final dashboard screenshot
    ├── star_schema.png       # Power Pivot star schema (model diagram)
    └── pivot_tables.png      # Pivot tables that feed the dashboard charts
```

### Which workbook does what?

| Workbook | Role | Contains |
|---|---|---|
| **`Orders.xlsx`** | **Data preparation** (Power Query) | Consolidation of the 12 monthly Orders CSV files into one table, plus the cleaning and transformation steps for the Orders, Customers, Products and Date queries |
| **`PowerPivot.xlsx`** | **Analysis & presentation** (Power Pivot) | The data model (star schema and relationships), DAX measures, all pivot tables, and the interactive dashboard with slicers |

The cleaned tables from `Orders.xlsx` feed the data model in `PowerPivot.xlsx`. The same M code is also saved as plain text in `power_query/sales_dashboard_queries.txt` so it can be read directly on GitHub without opening Excel.

## 5. Dataset

The source data has three parts, prepared as four Power Query queries:

| Source | Grain | Columns |
|---|---|---|
| Customers | One row per customer | CustomerID, CustomerName, Region |
| Products | One row per product | ProductID, ProductName, Category, Price |
| Orders (12 monthly CSV files, one per month) | One row per order line | OrderID, CustomerID, ProductID, OrderDate, Quantity |

The `Date` table is generated from the order dates. The raw CSV files are **not included** in this repository; the consolidated and cleaned results live inside `Orders.xlsx`. The data is a practice dataset and contains no real personal information.

## 6. Workflow

```mermaid
flowchart LR
    A[Raw CSV files<br/>12 monthly Orders + Customers + Products] --> B[Orders.xlsx<br/>Power Query: consolidate & clean]
    B --> C[PowerPivot.xlsx<br/>Data model: star schema + DAX]
    C --> D[Pivot tables]
    D --> E[Interactive dashboard]
```

---

## 7. Stage 1: Data Cleaning (Power Query)

**Workbook: `Orders.xlsx`.** The full step-by-step M code is also available in [`power_query/sales_dashboard_queries.txt`](power_query/sales_dashboard_queries.txt).

### 7.1 Customers

| Step | Why |
|---|---|
| Promoted headers and set data types (`CustomerID` as integer, others as text) | Correct types for relationships and filtering |
| Trimmed and proper-cased `CustomerName` | Removed stray spaces and inconsistent capitalization |
| Removed spaces, trimmed, lowercased, then proper-cased `Region` | Standardized region names so each region appears only once |
| Split `CustomerName` into **First Name** and **Second Name** | Cleaner, more usable attributes |

### 7.2 Products

| Step | Why |
|---|---|
| Promoted headers and set data types | Consistent structure |
| Lowercased, then proper-cased `ProductName` | Standardized product names |
| Replaced the text value `"Two Hundred"` with `200` in `Price` | Fixed a data-entry error that blocked numeric conversion |
| Converted `Price` to **Currency** type | Allows revenue calculation (Quantity x Price) |

### 7.3 Orders (fact table)

| Step | Why |
|---|---|
| Combined all 12 monthly CSVs from the folder (`Folder.Files` + `Transform File` function), excluding hidden files | One table from many files |
| Kept `Source.Name` (file name) | Used to extract the month |
| Set data types | Integers for IDs and quantity, text for the raw date |
| Removed rows with missing `ProductID` or `Quantity` | Incomplete order lines cannot be valued |
| Trimmed `OrderDate` text | Removed stray spaces |
| Dropped the original `OrderID` and generated a new index as `OrderID` | Unique key across all files |
| Replaced `/` with `-` and split the date into three parts | Source dates were text in inconsistent formats |
| Extracted the **month** from the file name, set **year = 2024**, derived the **day** from the date parts (valid days 1 to 31) | Rebuilt reliable dates |
| Combined month-day-year and converted to **Date** type | A true date column for time intelligence |
| Removed helper columns and reordered | Clean final table |

### 7.4 Date table

| Step | Why |
|---|---|
| Took the `OrderDate` column from the cleaned orders | Date table covers exactly the dates in the data |
| Removed duplicates | One row per date (unique key for the relationship) |
| Added **Day, Month, Year, Quarter** (`Qtr1` to `Qtr4`) | Drives the slicers and time analysis |
| Sorted ascending | Chronological order |

---

## 8. Stage 2: Data Modeling (Power Pivot)

**Workbook: `PowerPivot.xlsx`.** The cleaned queries from Stage 1 are loaded to the **Data Model** and arranged as a **star schema**: one fact table (`Orders`) surrounded by three dimension tables.

![Star schema](images/star_schema.png)

### Relationships

| From (dimension, "one" side) | To (fact, "many" side) | Key |
|---|---|---|
| `Date` | `Orders` | `OrderDate` |
| `Products` | `Orders` | `ProductID` |
| `Customers` | `Orders` | `CustomerID` |

All relationships are **one-to-many** with a single filter direction from dimension to fact.

### Measures (DAX, calculated in Power Pivot)

| Measure | Purpose |
|---|---|
| `Total Sales` | Revenue = Quantity x Price |
| `Total Orders` | Number of orders |
| `Total Sold Units` | Sum of quantity |
| `Active Customers` | Distinct customers who ordered |
| `Avg Order Price` | Average order value |
| `Avg Revenue Per Customer` | Total sales divided by customers |
| `Avg Monthly Sales` | Average sales per month |
| `Total Sales Prev Month` | Previous month's sales, used for growth |
| `MOM GROWTH %` | (Current month - previous month) / previous month |
| `Regions Count`, `Categories Count` | Helper counts |

---

## 9. Stage 3: Pivot Tables

**Workbook: `PowerPivot.xlsx`.** Every dashboard visual is backed by a pivot table built on the data model.

![Pivot tables](images/pivot_tables.png)

| Pivot table | Feeds |
|---|---|
| Total Sales by Category | Total Sales By Category chart |
| Total Sales by Region | Sales In Regions chart |
| Top 10 Products by Sales (Top 10 filter) | Top 10 Products chart |
| Month, MoM Growth %, Total Sales | Monthly Sales & MoM Growth % combo chart |
| Category, Total Orders, Total Sold Units | Total Orders vs Sold Units combo chart |
| Region, Avg Monthly Sales (sorted descending) | Avg Sales In Regions chart |
| Region, Active Customers | Customers In Region donut chart |
| Year/Quarter, Avg Revenue Per Customer, Total Sales | Quarterly view |
| Single-value pivots | KPI cards (Total Sales, Orders, Units, Customers) |

---

## 10. Stage 4: Dashboard

**Workbook: `PowerPivot.xlsx`.**

![Dashboard](images/dashboard.png)

**Layout:** KPI cards across the top, rankings on the left, trends in the center, regional views on the right, and category views at the bottom.

| Visual | Chart type | Answers |
|---|---|---|
| KPI cards | Cards | Headline numbers at a glance |
| Top 10 Products by Sales | Horizontal bar | Best-selling products |
| Monthly Sales & MoM Growth % | Column + line (secondary axis) | Trend and volatility |
| Avg Sales In Regions | Horizontal bar (axis starts at $0, sorted) | Regional performance |
| Total Orders vs Sold Units | Column + line | Order and volume mix by category |
| Total Sales By Category | Column | Category contribution |
| Sales In Regions | Column | Regional totals |
| Customers In Region | Donut | Customer distribution |

**Interactivity:** the dashboard includes slicers for **Quarter, Region and Category**, plus an **OrderDate timeline** (top right), so every view can be filtered on the fly. Download `PowerPivot.xlsx` to try them.

**Design choices:** one dark navy and red palette, large KPI cards, data labels on charts, and sorted ranking charts with axes starting at zero to avoid misleading comparisons.

---

## 11. Key Insights

- **Clothing is the #1 category** at $29.10M (about 29% of sales), followed by **Toys** at $25.38M. **Furniture is the lowest** at $10.43M (about 10%).
- **Volume is nearly flat across categories** (about 21.3K to 21.9K units each), so category revenue is driven by **price per unit**, not volume. Roughly: Clothing about $1,330 per unit, Toys about $1,190, Electronics about $870, Books about $800, Furniture about $480.
- **Top 10 products generate about $63.6M**, roughly 63% of total sales. **Doll** leads at $8.15M, followed by Shirt ($7.21M) and Pants ($6.57M).
- **Mansoura is the top region** ($21.02M total, $1.75M average monthly sales). **Alexandria is the lowest** ($18.66M total, $1.56M average monthly) and also has the fewest customers (56 vs 62 in Mansoura).
- **Sales are stable across quarters**: Q1 $25.13M, Q2 $25.68M, Q3 $25.30M, Q4 $25.00M.
- **Monthly pattern:** the strongest growth was in **April (+2.95%)** and the sharpest drop in **June (-3.03%)**. Sales peaked in **May ($8.66M)** and were lowest in **December ($8.29M)**, with a mild downward drift in the second half of the year.
- **Clothing has the most orders** (4,007) while **Toys has the fewest** (3,829).

## 12. Recommendations

1. **Protect the Clothing and Toys lines.** Together they bring over half of revenue.
2. **Investigate Furniture.** Volume is on par with other categories, so low revenue points to pricing or product mix.
3. **Grow Alexandria.** It has the fewest customers and the lowest average sales, so it has the most upside.
4. **Review the June dip and the end-of-year decline.** Check for promotions, stock issues or seasonality.
5. **Build on the top products** with bundles or promotions, and diversify so sales depend less on a few items.

---

## 13. How to Use This Project

1. Clone or download the repository.
2. Open **`PowerPivot.xlsx`** in Excel to explore the data model (**Power Pivot > Manage**), the DAX measures, the pivot tables and the interactive dashboard. Power Pivot requires a desktop version of Excel for Windows.
3. Use the slicers and timeline on the dashboard sheet to filter by quarter, region, category and date.
4. Open **`Orders.xlsx`** and go to **Data > Queries & Connections** (then right-click a query and choose **Edit**) to inspect the Power Query steps, or read them as text in [`power_query/sales_dashboard_queries.txt`](power_query/sales_dashboard_queries.txt).
5. **Note:** the raw CSV files are not included in this repository, so **Refresh All** in `Orders.xlsx` will not work unless you point each query's `Source` step to your own copy of the files.

## 14. Author & Contact

**Mahmoud Ahmed Eweda**
Junior Data Analyst

- LinkedIn: [linkedin.com/in/mahmoud-eweda-897ba7443](https://www.linkedin.com/in/mahmoud-eweda-897ba7443)
- Email: [mahmoudahmed.eweda1@gmail.com](mailto:mahmoudahmed.eweda1@gmail.com)

If you found this project useful, please give it a star.
