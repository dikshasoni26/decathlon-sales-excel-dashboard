# Decathlon Sales & Customer Analytics Dashboard | Excel

## Project Overview

This project is a fully dynamic **Sales & Customer Analytics Dashboard** for **Decathlon**, built entirely in **Microsoft Excel**.

Designed with interactive **Year** and **Month** slicers, it enables users to explore revenue performance, order volume, customer retention, gender distribution, and top-performing sports categories across different time periods.

---

## Dashboard Preview

![Decathlon Sales & Customer Analytics Dashboard](dashboard%20Dashboard.png)

---

## Dashboard Sections & Visuals

- **Interactive Slicers:** Filter dashboard data dynamically by Year (2024–2026) and Month.
- **Executive KPI Cards with Sparklines:** Track Total Sales, Total Orders, Total Customers, and Average Order Value (AOV), alongside Year-over-Year (YoY %) indicators and monthly sales trends.
- **Dynamic Top 5 Sports Types:** Automatically ranks the top five sports categories, such as Cricket, Cycling, Gym, Outdoor, and Running, with category sales and order counts.
- **Sales & Retention Trends:** Area and line charts visualize Sales Over Time and Customer Retention Rate across months.
- **Category & Demographic Breakdown:** Donut charts display Sales by Product Category (Badminton, Camping, Cricket, Cycling, Fitness, Football) and Sales by Gender (Male vs. Female).

---

## Excel Techniques & Features Used

- **Power Query (ETL):** Automated data cleaning, standardization, and transformation of raw transactional records.
- **Dynamic Formulas & Lookups:** Used `XLOOKUP`, `SUMIFS`, `COUNTIFS`, and the `IMAGE` function to dynamically update rankings, metrics, and sports category visuals.
- **Custom Number Formatting:** Applied Indian currency formatting (₹ in Cr, L, and K) and conditional directional arrows (▲ / ▼) for YoY performance tracking.
- **Interactive Controls & Visual Design:** Integrated slicers, sparklines, and custom KPI cards into a cohesive blue-themed dashboard.

---

## Repository Contents

- `Decathlon_Dashboard.xlsx` – Complete Excel workbook containing raw data, Power Query transformations, dynamic calculation tables, and the interactive dashboard.
- `dashboard Dashboard.png` – High-resolution dashboard preview image.
- `README.md` – Project documentation.

---

## How to Use This Project

1. **Download the Workbook:** Open `Decathlon_Dashboard.xlsx` in the repository and select Download raw file.
2. **Open in Excel:** Use Microsoft Excel (Microsoft 365 / Excel 2021+) for support of functions such as `XLOOKUP` and `IMAGE`.
3. **Enable Content:** Enable workbook content if prompted.
4. **Interact with Slicers:** Select any Year or Month to explore sales performance, KPIs, monthly trends, sports rankings, and charts.

---

## Project Objective

To transform raw sales transaction data into meaningful business insights by analyzing revenue trends, customer behavior, product categories, and sales performance, supporting better data-driven decision-making.
