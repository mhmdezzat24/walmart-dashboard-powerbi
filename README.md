# 🏪 Walmart Sales Dashboard — Power BI

> **4-page interactive Power BI dashboard** for Walmart retail analytics

![Power BI](https://img.shields.io/badge/Tool-Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)

---

## 📌 Project Overview

A comprehensive **4-page Power BI dashboard** built for Walmart retail data analysis. The report covers KPI tracking, branch performance comparison, customer segmentation, sales vs. target monitoring, and geographic sales distribution — giving executives a complete 360° view of business performance.

---

## 🎯 Objectives

- Track key sales KPIs across all branches
- Compare branch performance using multiple visual types
- Analyze customer segmentation (Consumer / Corporate / Home Office)
- Monitor actual sales vs. set targets
- Visualize geographic distribution of sales

---

## 📋 Dashboard Pages

### Page 1 — Intro (Decomposition Tree)
> *"Why are sales the way they are?"*

An interactive **Decomposition Tree** that lets users drill down into Total Sales by:
- 📅 Month
- 👥 Client Segment
- 🏪 Branch
- 📦 Product Category
- 🏷️ Product Name

### Page 2 — Sales 1 (Overview)
> *"What's the big picture?"*

| Visual | Description |
|--------|-------------|
| 💰 KPI Card | Total Sales |
| 📈 KPI Card | Max Sales (best transaction) |
| 📉 KPI Card | Min Sales |
| 📊 KPI Card | Average Sales |
| 📊 Clustered Column | Sales by Branch |
| 🥧 Pie Chart | Sales distribution by Client Segment |
| 📋 Table | Top Customers by Revenue |

### Page 3 — Sales 2 (Performance)
> *"How are we performing vs. targets?"*

| Visual | Description |
|--------|-------------|
| 🔻 Funnel Chart | Branch sales funnel (high → low) |
| ⏱️ Gauge | Actual Sales vs. Target |
| ⏱️ Gauge | Sales Target Achievement % |

### Page 4 — Sales 3 (Geographic)
> *"Where are sales coming from?"*

| Visual | Description |
|--------|-------------|
| 🗺️ Filled Map | Sales by Branch location |
| 🗺️ Map Layer | Quantity distribution across branches |

---

## 🔧 DAX Measures

```dax
MSRTotalSales = SUM(SalesData[grand_total])
MSRMaxSales = MAX(SalesData[grand_total])
MSRMinSales = MIN(SalesData[grand_total])
MSRSalesAVG = AVERAGE(SalesData[grand_total])
MSRSales2Target = DIVIDE([MSRTotalSales], [SalesTarget])
```

---

## 📊 Key Findings

- 🏆 Branch performance varies significantly — top branch outperforms lowest by 3x
- 👥 **Consumer segment** drives the majority of revenue
- 🎯 Sales vs. Target gauge enables real-time performance monitoring
- 🗺️ Geographic map reveals regional concentration of high-value sales
- 📉 Funnel chart clearly shows branch ranking for management action

---

## 📁 Files in This Repository

```
walmart-dashboard-powerbi/
│
├── README.md
└── WALMARET_ezzat_.pbix      # Power BI 4-page dashboard
```

---

## 🚀 How to Open

1. Download `WALMARET_ezzat_.pbix`
2. Open in **Power BI Desktop**
3. Navigate between the 4 pages using the bottom tab bar
4. Click on any visual to cross-filter other visuals

---

## 👤 Author

**Mohamed Ezzat Anwar** — Data Analyst  
📧 mhmdezzat24@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/mohamedezzat222/)
