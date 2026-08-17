# Power BI Data Modeling Project — From Nightmare Dataset to Clean Star Schema

## 📌 Overview
This project takes a deliberately messy, real-world-style Power BI dataset — 23+ raw tables with no relationships, many-to-many joins, mixed naming conventions, duplicate tables, hidden dimensions buried inside fact tables, and multiple grains mixed together — and transforms it into a clean, production-ready **star/galaxy schema** following dimensional modeling best practices.

The goal was to simulate exactly what a Data Analyst / BI Developer encounters in a real company: a chaotic source system that needs to be reshaped into a model that is fast, accurate, and easy to build reports on top of.

Course reference: *Data Modeling in Power BI Full Course for Beginners* by Data with Baraa (followed the "Nightmare Project" hands-on chapter and rebuilt it independently).

---

## 🧩 Before: The Raw ("Nightmare") Data Model
23 unrelated staging tables imported as-is from source files — no relationships, inconsistent naming (PascalCase, camelCase, raw column headers), duplicate tables (`Sheet1` vs `shipments`), hidden dimensions inside fact tables, header/detail tables not linked (`ORDERS_2025`, `ORDERS_2026`, `order_line_items`, `INVOICES`, `invoice_lines`, `payments`, `CAMPAIGN_LOG`, `campaign_skus`, etc.), and several tables with no keys at all.

![Raw disconnected data model](screenshots/before_raw_model.png)

---

## ✅ After: The Final Star Schema
A clean galaxy schema (multiple fact tables sharing conformed dimensions) with correct cardinality (1-to-many), single-direction filters flowing from dimensions → facts, and no direct fact-to-fact relationships.

![Final clean star schema](screenshots/after_star_schema.png)

**Fact tables:**
- `fact_sales` — grain: one line item per order (core transactional fact)
- `fact_order_process` — accumulating snapshot fact tracking order → shipment → delivery → invoice → payment dates for the same order
- `fact_inventory` — monthly stock levels per product (unpivoted from a wide monthly table)
- `fact_sales_target` — planned monthly revenue target
- `fact_campaign_spend` — daily marketing spend/clicks/impressions per campaign
- `fact_promotion_coverage` — a **factless fact** bridging campaigns to the products included in them (no measures, tracks occurrence only)

**Dimension tables:**
- `dim_customer` — consolidated from 6 raw tables (customer master, contacts, user details, addresses, cities, regions)
- `dim_product` — consolidated from products + subcategories (with category split out of a combined text field)
- `dim_geo` — role-playing dimension used twice on `fact_sales` (ship-to city and bill-to city)
- `dim_date` — auto-generated with `CALENDARAUTO()`, connected as a shared dimension across every fact that needs date intelligence
- `dim_campaign` — campaign context split out of the transactional campaign log
- `dim_order_flag` — a **junk dimension** bundling unrelated low-cardinality flags (order channel, status, priority) that were cluttering `fact_sales`
- `security` — mapping table for dynamic Row-Level Security (user email → allowed region)
- `_measures` — a dedicated blank table holding all standardized DAX measures (Total Sales, Total Orders, Total Active Customers, Average Order-to-Pay Days, etc.)

---

## 🛠️ Key Data Modeling Techniques Applied
1. **Grain identification** — explicitly determined "what one row represents" for every table before touching it, to avoid silent duplication errors.
2. **Header/detail (order + order lines) pattern** — built the core fact from the lowest-grain detail table, then merged the header back in for context, instead of linking two fact tables directly.
3. **Junk dimension** — bundled unrelated flag columns (channel, status, priority) into one small dimension instead of creating a separate table per column.
4. **Role-playing dimension** — reused `dim_geo` twice (ship-to / bill-to) via one active + one inactive relationship, resolved in DAX with `USERELATIONSHIP`.
5. **Bridge / shared (conformed) dimension** — connected multiple fact tables (`fact_sales`, `fact_inventory`, `fact_campaign_spend`) only through shared dimensions (`dim_product`, `dim_customer`, `dim_date`) — never fact-to-fact.
6. **Factless fact table** — `fact_promotion_coverage` tracks which products were part of which campaign with no numeric measures at all.
7. **Accumulating snapshot fact** — `fact_order_process` consolidates order, shipment, delivery, invoice and payment milestone dates into a single row per order to answer "how long does it take from X to Y" questions.
8. **Data quality fixes in Power Query** — removed duplicate product rows, standardized nulls before merging, split combined text columns (category|subcategory), unpivoted a wide monthly inventory table into rows, fixed white-space issues before key matching.
9. **Naming standards** — enforced `snake_case`, `dim_` / `fact_` prefixes, `_key` suffix for surrogate keys, consistent date formats, and disabled unnecessary auto-summarization on ID columns.
10. **Row-Level Security (RLS)** — implemented dynamic RLS using a `security` mapping table, `USERPRINCIPALNAME()`, and a DAX filter expression on `dim_customer`, tested with "View As" for multiple simulated users.
11. **Numbers protected at every step** — validated the core `Total Sales` figure before and after every merge/transformation to catch silent errors (a bad merge that doubled totals was caught and fixed this way).
12. **Centralized measures table** — all reusable business logic (Total Sales, Total Orders via `DISTINCTCOUNT`, Total Active Customers, Average Order-to-Pay) stored in one `_measures` table instead of scattered across fact tables.

---

## 🔧 Tools Used
- Power BI Desktop (Data Modeling view, Power Query Editor, DAX)
- Star schema / dimensional modeling principles
- DAX: `CALCULATE`, `USERELATIONSHIP`, `USERPRINCIPALNAME`, `DISTINCTCOUNT`, `DATEDIFF`, `CALENDARAUTO`

---

## 📈 Outcome
- Reduced 23+ disconnected, duplicated raw tables into a clean galaxy schema with correctly typed relationships and single-direction filtering.
- Eliminated many-to-many relationship warnings and ambiguous filter paths.
- Enabled cross-fact analysis (e.g., Sales vs. Budget vs. Inventory by month) through shared dimensions instead of fragile direct fact links.
- Implemented enterprise-style dynamic Row-Level Security.
- Delivered a model that is fast, trustworthy, and easy for anyone to build reports on without needing to understand the underlying mess.

---

## 📁 Repo Contents
```
powerbi-data-modeling-nightmare-project/
├── dataset_new.xlsx           # original messy source tables (as provided)
├── powerbi_model.pbix         # final Power BI file with the cleaned star schema
├── screenshots/
│   ├── before_raw_model.png   # raw disconnected 23-table model
│   └── after_star_schema.png  # final clean star/galaxy schema
└── README.md
```

---

## 🙋 About Me
Akash Kumar — Data Analyst (Fresher), MCA 2025, GLA University Mathura. Skilled in SQL Server, Power BI (DAX, Power Query, star schema modeling), Excel, and Python (Pandas, NumPy).
📍 Noida, NCR | GitHub: [github.com/akash-thakur05](https://github.com/akash-thakur05) | LinkedIn: [linkedin.com/in/aakash-thakur05](https://linkedin.com/in/aakash-thakur05)
