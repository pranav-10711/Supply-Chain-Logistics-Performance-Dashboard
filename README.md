# 🚚 Supply Chain Logistics Performance Dashboard

An interactive Excel dashboard analyzing 2,000 US shipment records to uncover 
carrier performance issues, seasonal delay patterns, and geographic distribution 
insights across the US logistics network.

---

## 📊 Project Overview

| Detail | Info |
|---|---|
| **Tool** | Microsoft Excel |
| **Dataset** | US Logistics Performance Dataset (Kaggle) |
| **Records** | 2,000 shipments |
| **Time Period** | January – December 2023 |
| **Carriers** | 7 (UPS, DHL, FedEx, USPS, OnTrac, LaserShip, Amazon Logistics) |
| **Warehouses** | 10 US origin warehouses |
| **Destinations** | 15 US cities |

---

## 🔍 Business Problem

- Shipments frequently delayed across multiple carriers with no clear visibility into root causes
- 41 missing cost records and 32 missing delivery dates creating gaps in performance reporting
- No geographic visibility into destination-level shipment distribution
- No data-driven basis for carrier selection or seasonal capacity planning

---

## 🛠 Data Cleaning Process

| Step | Action | Method |
|---|---|---|
| Missing Delivery Dates (32 rows) | Estimated using Shipment_Date + Transit_Days | Excel formula |
| Missing Cost Values (41 rows) | Estimated using carrier avg cost-per-mile × distance | VLOOKUP + AVERAGEIF |
| Outlier Detection | Flagged statistically unusual Weight & Cost values | IQR Method (Q3 + 1.5×IQR) |
| Calculated Columns | Added 12 new analytical fields | Excel formulas |

**Calculated columns added:**
`Cost_Filled` | `Delivery_Date_Filled` | `Cost_per_Mile` | `Cost_per_Kg` |
`Shipment_Month` | `Shipment_Quarter` | `Is_Delayed` | `Is_Problem_Shipment` |
`Weight_Outlier_Flag` | `Cost_Outlier_Flag` | `Cost_per_Mile_Helper` | `Data_Quality_Note`

---

## 📈 Dashboard Features

- **4 KPI Cards** — Total Shipments, Total Cost, % Delayed, Avg Cost per Shipment
- **6 Interactive Charts:**
  - 📊 Delay Rate by Carrier (Column Chart)
  - 📈 Delay Rate Trend by Month (Line Chart)
  - 🥧 Shipment Status Breakdown (Pie Chart)
  - 📊 Shipment Volume by Warehouse (Column Chart)
  - 📊 Top Destinations by Volume (Horizontal Bar Chart)
  - 🗺 Shipment Volume by Destination (US Map Chart)
- **2 Dynamic Slicers** — Filter by Carrier & Quarter (connected across 5 pivot charts)
- **Key Insights Panel** — 3 data-driven findings highlighted on the dashboard

---

## 💡 Key Findings

| Finding | Detail |
|---|---|
| 🔴 Highest delay carrier | DHL — 13.9% delay rate |
| 🟢 Most reliable carrier | USPS — 7.2% delay rate |
| 📅 Peak delay month | December — 14.1% (holiday season) |
| ✅ Overall delivery success | 82.4% of shipments delivered on time |
| 📦 Top destination city | Chicago — 154 shipments received |
| 🏭 Highest volume warehouse | Warehouse_LA — 214 shipments |
| ⚠ Lowest volume warehouse | Warehouse_NYC — 161 shipments |

---

## 💼 Business Recommendations

1. **Reduce DHL dependency** — Shift time-sensitive shipments to USPS (7.2%) or LaserShip (8.6%)
2. **Prepare for December surge** — Pre-allocate extra carrier capacity in Nov–Dec
3. **Investigate high-cost outliers** — Review shipments with extreme costs (up to $6,562)
4. **Focus on NYC warehouse throughput** — Lowest volume despite highest-population metro area

---
