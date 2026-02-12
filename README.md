
# 📊 Power BI – BFLubs 2022 Sales Performance Analysis

End-to-end Business Intelligence project analyzing BFLubs' 2022 commercial performance using Power BI. This dashboard transforms raw transactional data into executive-level insights, supporting data-driven decision-making across customers, products, regions, and operational units.

## 🏢 Business Context

BFLubs is a fictional company specializing in industrial lubricants and additives. The objective of this project was to evaluate 2022 sales performance and answer critical business questions related to:

- Revenue growth and volatility
- Margin sustainability
- Customer concentration risks
- Product portfolio balance
- Regional and plant-level performance

## 📈 2022 Executive Summary

| KPI | Value |
|-----|-------|
| Revenue | R$ 245.8M |
| Gross Margin | 55.5% |
| Total Orders | 220K |
| Active Customers | 1,000 |
| Product Mix | Lubricants (88%) · Additives (12%) |
| Largest MoM Peak | March (+23.6%) |
| Largest MoM Drop | April (-19.8%) |

## 🎯 Business Problem

**Core Question:** 
How did BFLubs truly perform in 2022 — where did we grow, where did we lose, and what can we improve?

The analysis evaluates:
- Revenue, cost, margin evolution
- Month-over-month (MoM) volatility
- Customer value and frequency
- Geographic and plant performance
- Category and SKU concentration

## 👥 Stakeholder Mapping

| Stakeholder | Analytical Focus |
|-------------|------------------|
| Executive Leadership | Revenue, Margin %, Concentration Risks |
| Sales Managers | Customer Value, Frequency, Geo Insights |
| Operations | Plant Performance, SKU Behavior |
| Product Teams | Portfolio Balance & Additives Expansion |

## 🗂️ Data Overview

- **219,984** rows
- **1,000** active customers
- Single transactional sales table
- Time coverage: Full year 2022

**Key Data Domains:**
- Orders & Time
- Customers
- Products & Categories
- Financial Metrics
- Plants & Regions
- Geo Coordinates

## 🛠️ Data Preparation & Governance

Professional BI governance principles applied:
- Standardized column names & data types
- Duplicate and null validation
- Normalized product/category descriptions
- Calendar table creation
- Version-controlled DAX measures

**Tools Used:**
- Excel (initial exploration)
- Power Query (ETL)
- Power BI Desktop (modeling & dashboard)
- DAX (metrics & segmentation)
- Power BI Service (publishing)
- Figma (UI prototyping)

## 🧠 Data Modeling Strategy

A lean architecture was adopted due to the single denormalized table:
- **Fact Table:** 2022 Sales
- **Calendar Table:** Dedicated time dimension

**Why not a full star schema?**
- All dimensional attributes existed in the fact table
- Dataset size (~200K rows) allowed efficient performance
- Simplified development and transparency

## 📊 Key DAX Measures

```dax
Revenue = SUM('2022_Sales'[REVENUE])

Revenue PM = CALCULATE([Revenue], DATEADD('dcalendario'[Date], -1, MONTH))

Revenue MoM % = 
VAR Prev = [Revenue PM]
RETURN IF(ISBLANK(Prev), BLANK(), DIVIDE([Revenue] - Prev, Prev))

Customer AOV = DIVIDE([Revenue by Customer], [Customer Frequency])
```

## 🔍 Strategic Customer Segmentation

**Value Segment:**
- Low Value: < R$ 100K
- Mid Value: R$ 100K – 400K
- High Value: > R$ 400K

**Frequency Segment:**
- Low: 1–2 orders
- Medium: 3–5 orders
- High: 6+ orders

## 📊 Dashboard Structure

**1. Sales Overview — Executive Summary**
- Revenue, Margin, Costs, Total Orders
- Geographic revenue distribution
- Monthly trend curve 

**2. Growth & Performance — Time Evolution**
- Revenue & Margin evolution
- MoM% variations
- Seasonality patterns

**3. Customer Insights — Revenue Drivers**
- Top revenue heatmap
- Customer segmentation
- Concentration risk analysis

**4. Product Insights — Portfolio Depth**
- Category breakdown (88% Lubricants, 12% Additives)
- SKU concentration analysis

## 📸 Dashboard Preview

**Sales Overview**
![pag1](https://github.com/user-attachments/assets/ef4265e2-f3e0-49b6-93b0-be171d63be1a)

**Growth & Performance**
![pag2](https://github.com/user-attachments/assets/f6c7aa04-4dc3-4c4a-9872-c5484f60d768)

**Customer Insights**
![pag3](https://github.com/user-attachments/assets/6f7d8470-b871-48f1-a767-05ad573d8d12)

**Product Insights**
![pag4](https://github.com/user-attachments/assets/a4ffaf88-d54b-48cc-adad-44ba3e1fa7c0)

**Sales Overview details**
<img width="957" height="536" alt="pagdetails" src="https://github.com/user-attachments/assets/8e3b2f8c-8715-402e-9bed-151cb5b54292" />

**Tooltip**

<img width="791" height="519" alt="tooltip" src="https://github.com/user-attachments/assets/fce9c8f3-8784-422d-ad26-ac63d2e6e28b" />


## 🚀 Key Recommendations

1. **Strengthen relationship management** for high-value customers
2. **Expand mid-value customer base** to reduce volatility
3. **Diversify product portfolio** — grow additives beyond 12%
4. **Optimize SKU strategy** to reduce dependency

## 📎 About This Project

Inspired by a dataset provided by Professor Bruce Fonseca (Comunidade de Análise de Dados).

**Enhancements in this version:**
- Advanced segmentation logic
- Additional KPIs
- Custom tooltips
- Drill-through navigation
- Four analytical pages

## 🔗 Interactive Dashboard

🔗 **[Open Interactive Report](https://app.powerbi.com/view?r=eyJrIjoiYTBjYjVmZTYtYjk3Yi00NjM4LTk2ZTktMGZiMzY3MWQ2Nzc5IiwidCI6ImJlMzIyOTBmLTRkNTgtNGY1Yy05ODY2LWJiZmQxNzMwZGU3OCIsImMiOjN9)**

