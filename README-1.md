# 📊 DecodeLabs – Data Analytics Project 3
## SQL Data Analysis · Batch 2026

> *"Stop typing syntax — start thinking like a compiler."*

---

## 🗂 Project Overview

This project is the **SQL extraction phase** of the DecodeLabs Industrial Training Kit.  
The goal is to write structured SQL queries that filter, group, and aggregate a raw sales dataset into actionable business intelligence.

**Dataset:** `sql_sales_dataset.csv` — 120 sales records across 4 Indian regions with 16 columns.

---

## 📁 File Structure

```
project-3/
├── sql_analysis.py          ← Main analysis script (20 queries)
├── sql_sales_dataset.csv    ← Raw dataset (120 rows × 16 columns)
└── README.md                ← This file
```

---

## 🗃 Dataset Schema

| Column | Type | Description |
|---|---|---|
| `Order_ID` | INTEGER | Unique order identifier |
| `Date` | TEXT (YYYY-MM-DD) | Order date |
| `Region` | TEXT | North / South / East / West |
| `City` | TEXT | 12 Indian cities |
| `Product_Category` | TEXT | Electronics / Grocery / Clothing / Furniture |
| `Product_Name` | TEXT | Specific product |
| `Units_Sold` | INTEGER | Quantity ordered |
| `Unit_Price` | REAL | Price per unit (₹) |
| `Total_Revenue` | REAL | Units_Sold × Unit_Price |
| `Discount_Pct` | REAL | Discount applied (%) |
| `Customer_Age` | INTEGER | Age of customer |
| `Customer_Gender` | TEXT | Male / Female |
| `Payment_Method` | TEXT | Cash / UPI / Debit Card / Credit Card / Net Banking |
| `Customer_Type` | TEXT | B2B / B2C |
| `Salesperson` | TEXT | Name of sales rep |
| `Return_Status` | TEXT | Yes / No |

---

## ⚙️ How to Run

### Requirements
- Python 3.7+ (no external libraries needed — uses built-in `sqlite3` and `csv`)

### Steps

```bash
# 1. Clone / download the project folder
# 2. Make sure both files are in the same directory
# 3. Run:
python3 sql_analysis.py
```

Output prints all 20 query results directly to the terminal.

---

## 🔍 Queries Covered (20 Total)

| # | Query | SQL Concepts Used |
|---|---|---|
| Q1 | Preview first 5 rows | `SELECT`, `LIMIT` |
| Q2 | South region orders | `WHERE` (equality) |
| Q3 | High-value orders > ₹1,00,000 | `WHERE` (comparison), `ORDER BY` |
| Q4 | Electronics products only | `WHERE LIKE` |
| Q5 | Top 10 orders by revenue | `ORDER BY DESC`, `LIMIT` |
| Q6 | Total order count | `COUNT(*)` |
| Q7 | Total revenue | `SUM()` |
| Q8 | Average discount % | `AVG()`, `ROUND()` |
| Q9 | Revenue by region | `GROUP BY`, `COUNT`, `SUM`, `AVG` |
| Q10 | Revenue by product category | `GROUP BY`, aggregations |
| Q11 | Top 5 salespersons | `GROUP BY`, `ORDER BY`, `LIMIT` |
| Q12 | Orders by payment method | `GROUP BY`, `AVG` |
| Q13 | B2B vs B2C revenue (no returns) | `WHERE` + `GROUP BY` |
| Q14 | Revenue by city | `GROUP BY` multi-column |
| Q15 | High-revenue categories | `GROUP BY` + `HAVING` |
| Q16 | Salespersons with 10+ orders | `HAVING COUNT(*)` |
| Q17 | Gender-wise avg age & revenue | `GROUP BY`, `AVG` |
| Q18 | Monthly revenue trend | `strftime()`, `GROUP BY` |
| Q19 | Return rate by category | `CASE WHEN`, `GROUP BY` |
| Q20 | Revenue by discount band | `CASE WHEN` bucketing |

---

## 💡 Key SQL Concepts Demonstrated

### Execution Order (machine reads in this order)
```
1. FROM / JOIN   → locates the data source
2. WHERE         → filters individual rows
3. GROUP BY      → organises rows into buckets
4. HAVING        → filters aggregated buckets
5. SELECT        → picks columns and computes aliases
6. ORDER BY      → sorts the final output
```

> ⚠️ **Alias Trap:** You cannot use a `SELECT` alias inside `WHERE` because `WHERE` runs before `SELECT`. Always filter on the original column name.

### WHERE vs HAVING
| Clause | Filters | Runs At |
|---|---|---|
| `WHERE` | Individual rows | Before grouping |
| `HAVING` | Aggregated groups | After `GROUP BY` |

### Aggregate Functions
| Function | Purpose |
|---|---|
| `COUNT(*)` | Counts every row including NULLs |
| `SUM(col)` | Totals a numeric column (ignores NULLs) |
| `AVG(col)` | Arithmetic mean (ignores NULLs) |

---

## 📈 Key Business Insights (from query results)

- **North region** leads all regions with ₹69.7L in total revenue.
- **Electronics** dominates categories — ₹1.58 Cr (76% of total revenue).
- **Vikram J.** is the top salesperson by revenue (₹62.4L, 17 orders).
- **Laptops & Smart TVs** are the top-selling products by value.
- **August 2024** was the highest-revenue month at ₹41.3L.
- **Grocery** has the highest return rate (20.59%), while **Furniture** is lowest (9.09%).
- **Higher discounts (11–20%)** correlate with higher average order value (₹3.59L).
- **Lucknow** is the top city by revenue (₹34.6L across 9 orders).

---

## 🧠 Learning Outcomes

By completing this project you can:

- Write `SELECT` queries with `WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`
- Apply aggregate functions: `COUNT`, `SUM`, `AVG`
- Use `CASE WHEN` to create computed/bucketed columns
- Understand SQL's logical execution order
- Translate business questions into precise SQL queries
- Extract actionable insights from raw tabular data

---

## 🏷 Project Info

| Field | Detail |
|---|---|
| Program | DecodeLabs Industrial Training – Data Analytics |
| Batch | 2026 |
| Track | Project 3 – SQL Data Analysis |
| Tool | Python 3 + SQLite (built-in) |
| Contact | decodelabs.tech@gmail.com |
| Website | www.decodelabs.tech |
