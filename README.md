# Enterprise Sales Performance & Regional Insights Pipeline
**An End-to-End Analytics Solution Bridging Database Architecture & Visual Storytelling**

## Project Overview
This repository contains an industry-grade, two-page executive analytics dashboard engineered to bridge transactional data records with high-impact business intelligence. The pipeline structures and aggregates operational data to deliver clean performance visibility for C-suite executives and regional operational managers.

---

## Dashboard Preview

### 📱 Page 1: Executive Sales Performance (The "What")
*Focuses on macro-level operational success metrics, product ranking distribution, and revenue generation.*
![Page 1 Landing View](assets/page1.png)

### 🌍 Page 2: Regional Insights Module (The "Where")
*Provides granular geographic depth mapping supply chains, physical territory footprints, and local performance margins.*
![Page 2 Regional View](assets/page2.png)

---

## Tech Stack & Architecture
* **Data Processing Layer:** SQL Notepad Data Aggregations (Ad-Hoc Query Inquiries)
* **Modeling & BI Layer:** Power BI Desktop (Star Schema Semantic Modeling, Multi-Page Layout Architecture)
* **Interactive UI/UX Features:** Native Dark Mode Canvas Theme, Cross-Page Synchronized Slicers, Matrix Hierarchy Drill-Downs

---

## Analytical Depth: Ad-Hoc Business Requests Answered
To support deeper operational decision-making beyond macro monitoring, this project tracks 12 core performance matrices across product lines, customer behavior, and regional stability. These datasets were independently extracted to solve targeted executive inquiries without cluttering the main dashboard dashboard UI:

### 📦 Product & Trend Analysis
* **Top 10 Products by Revenue:** Identifies the primary cash-flow drivers across all inventory sectors.
* **Sales Trend Over Time:** Tracks monthly revenue movements to isolate seasonal demand shifts.
* **Category-wise Revenue:** Evaluates the gross financial weight of major department classifications.

### 🌍 Regional & Geographic Depth
* **KPI Metrics:** Establishes the foundational baseline for global performance evaluation.
* **Best Region Analysis:** Maps out the absolute highest-performing geographic territories.
* **Region-wise Lowest Sales:** Highlights vulnerable geographic markets requiring strategic intervention.

### 👥 Customer Operational Insights
* **Top 10 Customers Contribution:** Measures customer loyalty concentration and enterprise account reliance.
* **Purchase Frequency:** Evaluates buying cycles to forecast fulfillment and supply chain volume.

---

## Core Engineering Highlights
1. **Bidirectional Relationship Modeling:** Configured complex semantic relationships (`1:*`) with multi-directional cross-filtering to ensure charts and KPI cards interact flawlessly.
2. **Synchronized Cross-Page Filters:** Implemented global state and category sync slicers, allowing seamless analytical deep dives across independent reporting canvases.
3. **Data Density Optimization:** Replaced repetitive charting components with high-density data matrices featuring conditional data bars to display multi-metric variables inside clean layout footprints.
4. **Data Profiling & Null Mitigation:** Identified an operational data gap where a significant percentage of historical transactions contained missing category links (`NULL`). Executed data profiling to isolate these records, applied fallback default classifications to preserve financial reconciliation, and documented the root data-entry vulnerability.
