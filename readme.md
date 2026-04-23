# E-Commerce Data Analysis — Dashboard Development

## Overview

This phase focuses on creating a structured **executive dashboard** designed for decision-making.

The objective is to shift from analysis to operational insight delivery by consolidating key metrics into a single visual layer.

The dashboard provides a high-level view of:

* Financial performance
* Customer behavior
* Operational efficiency

---

## Objectives

* Centralize critical KPIs in one interface
* Enable rapid performance assessment
* Highlight risks and inefficiencies
* Support strategic and tactical decisions

---

## Dashboard Structure

The dashboard is composed of 9 analytical components:

### 1. Customer Retention

* One-time vs repeat customers

**Key Insight:**
Customer retention is critically low, with the majority making only one purchase.

---

### 2. Revenue Trend Over Time

* Time series of revenue

**Key Insight:**
Revenue shows volatility with no consistent growth pattern.

---

### 3. Revenue by Channel

* Revenue contribution by acquisition source:

  * Instagram
  * Email
  * Google
  * Facebook
  * Referral

**Key Insight:**
Email and Instagram are the most effective channels.

---

### 4. Coupon Impact on AOV

* Average Order Value comparison:

  * With coupon
  * Without coupon

**Key Insight:**
Coupons reduce average order value, negatively impacting margins.

---

### 5. Revenue by Product

* Revenue distribution per product

**Key Insight:**
No dominant product; revenue is evenly distributed.

---

### 6. Order Status Distribution

* Delivered, Shipped, Pending, Returned, Cancelled

**Key Insight:**
Return and cancellation rates indicate operational inefficiencies.

---

### 7. Cart Size Distribution

* Number of items per cart

**Key Insight:**
Moderate basket size suggests potential for cross-selling.

---

### 8. Anomalous Transactions Detection

* Scatter plot with anomaly threshold

**Key Insight:**
Suspicious transactions identified, requiring fraud monitoring.

---

### 9. Top Customers by Spend

* Top 10 customers by total spend

**Key Insight:**
Revenue concentration among a small group of customers.

---

## Key Metrics Included

* Total Revenue
* Average Order Value (AOV)
* Customer Retention Rate
* Return Rate
* Revenue by Channel
* Revenue by Product
* Cart Size Distribution
* Anomaly Detection Indicators

---

## Design Principles

### 1. Prioritization

Focus on high-impact business insights identified during EDA:

* Retention
* Profitability
* Acquisition
* Risk

### 2. Clarity

* Simple, interpretable visualizations
* Minimal cognitive load
* Direct comparisons

### 3. Decision-Oriented

Each visualization answers a specific business question:

* Where is revenue coming from?
* What is reducing profitability?
* Which customers drive value?

---

## Technology Stack

* Python
* Pandas
* Matplotlib

---

## Key Insights from Dashboard

### Critical Issues

* Extremely low customer retention
* Ineffective coupon strategy

### Important Observations

* Revenue instability
* Noticeable return rates
* Dependency on high-value customers

### Opportunities

* Improve email marketing performance
* Introduce product bundling strategies
* Increase average cart size

---

## Business Impact

The dashboard enables:

* Rapid understanding of business performance
* Clear prioritization of strategic actions
* Continuous monitoring of key risks

---

## Project Structure

```
Week 2/
├── readme.md
├── dashboard/dasboard E Commerce.png
├── data/Dataset for Data Analytics.xlsx
├── notebooks/main.ipynb
```

---

## Limitations

* Static visualization (non-interactive)
* No dynamic filtering
* Based on historical data only

---

## Author

David Losasa
Data Analyst — 2026
E-Commerce Analytics Project
