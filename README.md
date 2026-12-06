#  Decathlon Sales & Customer Analytics Dashboard (Excel)

![Dashboard Preview](dashboard_preview.png)

##  Project Overview
This project is a fully dynamic **Sales & Customer Analytics Dashboard** for **Decathlon**, built entirely in **Microsoft Excel**. Designed with interactive **Year** and **Month** slicers, it enables stakeholders to explore revenue performance, order volume, customer retention, gender distribution, and top-performing sports categories across any selected timeframe.

---

##  Dashboard Sections & Visuals
* **Interactive Slicers:** Filter the entire dashboard dynamically by **Year** (`2024–2026`) and  filter top 5 sports type **Month** .
* **Executive KPI Cards with Sparklines:** Tracks **Total Sales**, **Total Orders**, **Total Customers**, and **Average Order Value (AOV)** alongside Year-over-Year (`YoY %`) variance indicators and monthly sparkline trends.
* **Dynamic Top 5 Sports Type:** Automatically ranks the top 5 sports categories (such as Cricket, Cycling, Gym, Outdoor, and Running) with dynamic sport illustrations, category sales, and order counts.
* **Sales & Retention Trends:** Area/line charts visualizing **Sales Over Time** and **Customer Retention Rate** across months.
* **Category & Demographic Breakdown:** Donut charts displaying **Sales by Product Category** (Badminton, Camping, Cricket, Cycling, Fitness, Football) and **Sales by Gender** (Male vs. Female split).

---

##  Excel Techniques & Features Used
* **Power Query (ETL):** Automated data cleaning, standardization, and transformation of raw transactional records.
* **Dynamic Formulas & Lookups:** Combined `XLOOKUP`, `SUMIFS`, `COUNTIFS`, and the `IMAGE` function to dynamically update rankings, metrics, and sport category visuals when slicers change.
* **Custom Number Formatting:** Applied Indian currency formatting (`₹` in Cr, L, and K) and conditional directional arrows (`▲` / `▼`) for YoY performance tracking.
* **Interactive Controls & Visual Design:** Connected slicers, sparklines, and custom UI cards in a cohesive blue monochrome theme.

---

## 📂 Repository Contents
* `Decathlon_Dashboard.xlsx` – Complete Excel workbook containing the raw data, Power Query transformations, dynamic calculation tables, and interactive dashboard.
* `dashboard Dashboard.png` – High-resolution preview image of the dashboard.
* `README.md` – Project documentation.

---

## Dashboard Preview

![decathlon-sales-excel-dashboard](dashboard%20Dashboard.png)

##  How to Use This Project
1. **Download the Workbook:** Click on `Decathlon_Sales_Dashboard.xlsx` in the repository and select **Download raw file**.
2. **Open in Excel:** Open using **Microsoft Excel (Microsoft 365 / Excel 2021+)** to ensure full support for `XLOOKUP` and `IMAGE` functions, then click **Enable Content**.
3. **Interact with Slicers:** Click any **Year** or **Month** button at the top of the dashboard to dynamically recalculate all KPIs, sparklines, top sports rankings, and charts.
