# 🏨 Hotel Revenue Analysis | Power BI Project

**Optimizing Revenue, Occupancy & Profitability Across Properties**

---

## 📌 Project Overview

In the hospitality industry, **revenue optimization and occupancy management** are critical drivers of profitability. Hotels must strategically balance **Average Daily Rate (ADR)**, **Occupancy %**, and **Revenue per Available Room (RevPAR)** while minimizing revenue leakage caused by cancellations and underutilized capacity.

This project analyzes hotel performance data using **interactive Power BI dashboards**, focusing on revenue drivers, city-level performance, booking behavior, cancellation impact, and category contribution (Luxury vs Business).

The objective is to uncover **actionable insights** that improve occupancy, reduce cancellations, and maximize overall revenue performance.

---

## 🎯 Project Objectives

* Analyze overall revenue and profitability metrics
* Evaluate ADR, RevPAR, and Occupancy performance
* Identify revenue leakage caused by cancellations
* Compare performance across cities and hotel categories
* Analyze booking platform performance
* Recommend strategies to improve realization and occupancy

---

## 🛠 Tools & Technologies

* **Power BI** – Data Visualization & Dashboarding
* **DAX** – KPI & Performance Calculations
* **Power Query** – Data Cleaning & Transformation
* **Star Schema Model** – Fact & Dimension Tables

---

## 📈 Key Metrics Tracked

* **Total Revenue**
* **RevPAR (Revenue per Available Room)**
* **ADR (Average Daily Rate)**
* **DSRN (Daily Sellable Room Nights)**
* **Occupancy %**
* **Realisation %**
* **Cancellation %**
* **Revenue by Category (Luxury vs Business)**
* **City-wise Performance**

---

## 🔍 Key Insights from the Dashboard

### 🔹 Overall Revenue Performance

* **Total Revenue:** ₹1.71 Billion
* **ADR:** ₹12.7K (Strong pricing power)
* **RevPAR:** ₹7,347
* **Occupancy:** 57.87% (Moderate utilization)
* **Realisation Rate:** 70.15%
* **Cancellation Leakage:** ~30%

**Insight:**
While pricing strategy (ADR) is strong, moderate occupancy and high cancellation leakage are limiting revenue maximization.

---

### 🔹 Revenue Composition by Category

* **Business Hotels:** 61.61% of total revenue
* **Luxury Hotels:** 38.39% of total revenue

**Insight:**
Business segment is the primary revenue driver. Strategic focus on corporate partnerships and weekday occupancy can further boost revenue.

---

### 🔹 City-wise Performance

* **Top Performing Cities:** Mumbai & Delhi
* Strong revenue contribution from metropolitan regions
* Higher ADR observed in premium cities

**Insight:**
Metro cities demonstrate higher pricing power and occupancy stability. Expansion or targeted promotions in these markets can enhance profitability.

---

### 🔹 Occupancy & Realisation Analysis

* Occupancy at ~58% suggests room capacity underutilization
* Realisation at 70% indicates cancellation-related revenue loss
* Weekend occupancy slightly higher than weekdays

**Business Meaning:**
Revenue can significantly increase without raising ADR if occupancy improves by even 5–10%.

---

### 🔹 Booking Platform Performance

* Variation in realization and ADR across platforms
* Some platforms show higher cancellation rates
* Direct booking platforms likely provide better margins

**Insight:**
Optimizing platform mix and encouraging direct bookings can improve net revenue realization.

---

## 📊 Dashboard Features

### 🏠 Executive Overview

* KPI Cards (Revenue, ADR, RevPAR, Occupancy, Realisation)
* Revenue by Category (Donut Chart)
* Week-on-Week Change Indicators

### 🌆 City & Property Analysis

* Property-level revenue breakdown
* Occupancy & ADR comparison
* City-wise performance metrics

### 📅 Trend Analysis

* Weekly revenue trends
* RevPAR & ADR fluctuations
* Occupancy movement over time

### 📉 Realisation & Cancellation Insights

* Booking platform comparison
* Cancellation % impact
* Realisation tracking

---

## 🧮 Sample KPI Formula (RevPAR)

```DAX id="revparcalc"
RevPAR =
DIVIDE(
    SUM(Revenue),
    SUM(Available Room Nights)
)
```

---

## 🚨 Problem Areas Identified

* 30% revenue leakage due to cancellations
* Moderate occupancy levels
* Platform-based performance inconsistency
* Underutilized weekday capacity

---

## 🛠 Strategic Recommendations

### 🔹 Increase Occupancy

* Introduce weekday corporate discounts
* Bundle offers for business travelers
* Target long-stay packages

### 🔹 Reduce Cancellations

* Implement stricter cancellation policies
* Offer small discounts for non-refundable bookings
* Improve booking confirmation communication

### 🔹 Optimize Platform Strategy

* Promote direct bookings via loyalty incentives
* Identify and renegotiate high-cancellation OTA contracts

### 🔹 Revenue Optimization

* Dynamic pricing during peak demand
* Upselling premium room categories
* Focus expansion in high-performing cities (Mumbai, Delhi)

---

## 📌 Business Impact

✔ Identifies revenue leakage points
✔ Enhances pricing & occupancy balance
✔ Supports city-level expansion decisions
✔ Improves cancellation management strategy
✔ Enables data-driven revenue optimization

---

## 📷 Dashboard Preview

<img width="774" height="530" alt="image" src="https://github.com/user-attachments/assets/eb13d199-922f-44f0-8c3e-7192bf401be4" />


---

## 🚀 Conclusion

This project demonstrates how **Power BI enables revenue intelligence in the hospitality sector**.

With strong ADR performance but moderate occupancy and high cancellation leakage, the opportunity lies in:

* Improving occupancy utilization
* Reducing cancellation impact
* Optimizing booking channel performance

By implementing targeted operational and pricing strategies, revenue can increase significantly without additional infrastructure investment.

---

## 👩‍💼 Author

**Arya Chavan**
Power BI | Business & Revenue Analytics


