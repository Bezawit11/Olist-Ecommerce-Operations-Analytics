# Olist-Ecommerce-Operations-Analytics
# 📦 E-Commerce Marketplace Operations & Logistics Analytics (Olist)

## 📌 Executive Summary
An end-to-end data analytics project diagnosing **revenue leakage, delivery SLA bottlenecks, seller concentration risk, and customer satisfaction drivers** across **99,000+ marketplace orders** in Brazil (2016–2018). 

Built using **MySQL** for relational schema design, upstream data cleaning, and exploratory SQL analysis, paired with **Power BI** for Star Schema data modeling, time-intelligence DAX, and interactive executive reporting.

---

## 🎯 Business Problem & Stakeholder Questions
Marketplace leadership needs visibility into why delivery delays happen, how logistics friction impacts customer review scores, and where revenue is leaking across sellers, categories, and payment methods:

1. **Revenue & GMV Growth:** What is the monthly Gross Merchandise Value (GMV) and order volume trend, excluding canceled/unavailable orders?
2. **Revenue Leakage:** How much potential revenue is lost to `canceled` and `unavailable` orders, and at which order-lifecycle stage do cancellations occur?
3. **Seller vs. Carrier Bottlenecks:** When deliveries miss their estimated SLA, is the delay driven by **seller dispatch lag** (`order_approved_at` → `order_delivered_carrier_date`) or **carrier transit lag** (`order_delivered_carrier_date` → `order_delivered_customer_date`)?
4. **SLA Impact on Customer Ratings:** How sharply does the average customer review score (`1–5`) drop when delivery exceeds `order_estimated_delivery_date`?
5. **Regional Logistics Friction:** Which states and cities suffer the highest late-delivery rates and freight-to-price ratios?
6. **Seller Concentration Risk (Pareto 80/20):** What percentage of sellers generate 80% of marketplace GMV, and which high-volume sellers have the worst dispatch delays?
7. **Payment & Installment Behavior:** How do payment methods (Credit Card installments vs. Boleto/Voucher) affect Average Order Value (AOV) and approval speed?
8. **True Repeat Purchase Rate & Cohort Retention:** What percentage of unique customers (`customer_unique_id`) place repeat orders, and how does cohort retention behave over time?
9. **Category Freight Economics:** Which product categories carry disproportionate shipping costs (`freight_value` vs. `price`)?
10. **Review Response Latency:** How quickly do customers submit reviews post-delivery, and do 1-star reviews arrive faster than 5-star reviews?

---

## 🏗️ Data Architecture & Tech Stack
* **Database & Cleaning:** MySQL (`CREATE TABLE`, indexing, CTEs, Window Functions, `CREATE VIEW` reporting layer)
* **BI & Data Modeling:** Power BI Desktop (Star Schema modeling, Query Folding, Dynamic DAX, Field Parameters, Drill-Through & Custom Tooltips)
* **Dataset:** [Brazilian E-Commerce Public Dataset by Olist](https://kaggle.com) (9 normalized relational tables)

### Entity-Relationship & Star Schema Design
*(Add a screenshot of your MySQL ERD or Power BI Model View here once built)*
* **Fact Tables / Views:** `vw_fact_orders`, `vw_fact_order_items`, `vw_fact_payments`, `vw_fact_reviews`
* **Dimension Tables:** `DimDate`, `vw_dim_customers`, `vw_dim_products`, `vw_dim_sellers`

---

## 🔍 Data Quality Audit & Cleaning Rules (MySQL)
*(Fill in your exact row counts and findings as you complete your Day 8–9 SQL audit)*
* **Customer ID Granularity Trap:** Resolved the 1:1 `customer_id` (per-order token) vs. `customer_unique_id` (true individual buyer) distinction to avoid undercounting repeat purchases.
* **Grain Mismatch Prevention:** Handled multi-item orders (`order_items`) and split-payment orders (`order_payments`) at their proper grains to prevent fan-out double counting.
* **Missing Timestamps & Category Translation:** Standardized Portuguese product category names via `product_category_name_translation` and flagged `NULL` approval/delivery timestamps by order status.

---

## 📊 Key Findings & Business Recommendations
*(Populate with quantified numbers from your Day 10 SQL EDA & Power BI dashboard)*
* **Finding 1 (Logistics & Ratings):** ...
* **Finding 2 (Revenue Leakage):** ...
* **Finding 3 (Seller Pareto & Risk):** ...
* **Actionable Recommendations:** ...

---

## 🖥️ Dashboard Preview
*(Add high-resolution PNG screenshots of Pages 1–3 here on Day 15–16)*
* **Page 1 — Executive Overview:** GMV, Order Volume, On-Time Delivery %, Average Review Score, and YoY Trends
* **Page 2 — Logistics & Seller Deep Dive:** Seller vs. Carrier delay breakdown, State-level SLA heatmap, and Seller Pareto analysis
* **Page 3 — Order & Seller Drill-Through:** Granular order-level diagnostic table with custom tooltips

---

## 📂 Repository Structure
```text
├── sql_scripts/
│   ├── 01_schema_and_load.sql
│   ├── 02_data_audit_and_cleaning_views.sql
│   └── 03_exploratory_business_analysis.sql
├── powerbi/
│   └── Olist_Operations_Dashboard.pbix
├── images/
│   └── (Dashboard & ERD screenshots)
└── README.md
```
