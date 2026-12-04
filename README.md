# Power BI Data Analytics Portfolio

A collection of end-to-end Business Intelligence dashboards built in **Power BI Desktop** focusing on data modeling, Power Query cleaning, DAX measures, and interactive KPI reporting.

---

## 1. Retail Sales Performance Dashboard
* **Tools:** Power BI Desktop, DAX, Power Query
* **Overview:** Interactive sales dashboard tracking **56K Total Revenue**, **3,123 Units Sold**, **50 Products**, and a **$100 Average Price** across Jan–Feb 2026.
* **Key Insights:**
  * **Category Split:** *Electronics* drives the highest revenue, while *Stationery* leads sales volume (**55.4%** of total units).
  * **Top Performers:** *South* and *West* lead regional revenue; *Smartphones* generate the highest product revenue.
  * **Interactivity:** Includes dynamic tile slicers for **Region**, **Category**, and a **Date Range** filter.

---

## 2. Heavy Supplier, Inventory & Warehouse Analytics
* **Tools:** Power BI Desktop, Star Schema Modeling, Power Query, DAX (`SUMX`, `DISTINCTCOUNT`)
* **Overview:** Comprehensive Supply Chain & Retail analytics solution built on a **25B revenue** dataset.
* **Key Highlights:**
  * **Data Modeling:** Designed a **Star Schema** linking Fact tables (*Sales/Purchase Orders, Invoices, Payments, Stock Ledger*) with Dimension tables (*Branches, Customers, Products, Suppliers, Inventory Master*).
  * **ETL & DAX:** Cleaned warehouse capacity fields in Power Query (removing `"sqft"` text) and used `SUMX` and `DISTINCTCOUNT` for accurate revenue, spend, and unique customer tracking.
  * **Modules Built:** Sales Performance by Branch, Procurement & Top Supplier Spend, and Warehouse Capacity & Stock Movements.

---

## 3. Global CO2 Emissions, Energy, GDP & Population Analysis (Tableau)
* **Tools:** Tableau Public / Desktop, Multi-Source Data Modeling, Geospatial Mapping
* **Overview:** Integrated four separate Excel datasets—**CO2 Emissions**, **Energy Consumption**, **GDP**, and **Total Population**—to analyze global carbon emissions alongside economic and demographic indicators.
* **Data Modeling & Preparation:**
  * Connected **CO2 Data Cleaned** (2,544 rows, 15 fields), **Energy**, **gdptotal**, and **totalpopulation** in Tableau's Data Source layer by linking **Country** and **Year** fields across sources.
  * Standardized country codes, regions, and date fields (`Year`) for accurate cross-dataset filtering and aggregation.
* **Key Visualization (`Sheet 1` – Global Emissions Map):**
  * Built an interactive filled world map (`Latitude` & `Longitude`) encoding **`SUM(CO2 (kt))`** by **`Country Name`** on Color and Detail.
  * Configured a **`YEAR(Year)` filter** to explore country-level CO2 emissions (`CO2 (kt)` and `CO2 Per Capita`) in relation to energy use (`kg of oil equivalent`), GDP, and population.
