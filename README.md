# Sales Intelligence & Time Intelligence Analytics Solution

*An end-to-end Power BI Business Intelligence project featuring Time Intelligence, Year-over-Year Analysis, Historical Performance Tracking, Moving Average Analytics, Product Performance Monitoring, Salesperson Analysis, and Executive Reporting.*

---

## 📋 Overview

This project is an end-to-end Business Intelligence solution developed in Power BI to analyze sales performance, shipment activity, product performance, salesperson effectiveness, historical trends, and executive-level business insights.

The solution uses a dimensional data model (**Star Schema**), advanced **DAX** calculations, and **Time Intelligence** functions to transform transactional shipment data into actionable business insights.

---

## 🎯 Business Problem

Organizations need visibility into sales performance across products, sales teams, locations, and time periods. This solution was developed to answer key business questions:

- How is the business performing overall?
- What are current Year-to-Date sales results?
- How do current sales compare with previous periods?
- Which products contribute the most to shipment volume?
- Which salespeople drive performance?
- Are sales improving or declining over time?
- What long-term trends exist beneath short-term fluctuations?
- Which locations contribute the most revenue?

---

## 🏗️ Solution Architecture

### Data Model
The solution follows a **Star Schema** design to enable efficient filtering, aggregation, and Time Intelligence calculations.

- **Fact Table:** `Shipments`
- **Dimension Tables:** `Calendar`, `Products`, `Sales Persons`

### Key Relationships
The `Shipments` fact table connects directly with:
- `Calendar Table`
- `Products Table`
- `Sales Person Table`

---

## 🛠️ Tools Used

- **Power BI Desktop**
- **DAX** (Data Analysis Expressions)
- **Power Query**
- **Data Modeling** & **Dimensional Modeling** (Star Schema)
- **Time Intelligence**

---

## 📈 Analytics Implemented

- **Time Intelligence:** Year-to-Date (YTD) Sales, Quarter-to-Date (QTD) Sales, Previous Year Sales, Year-over-Year Growth %
- **Trend Analysis:** Monthly Sales Trends, Daily Shipment Trends, Monthly Shipment Trends, Historical Shipment Comparisons
- **Statistical Analysis:** Moving Average Analysis
- **Performance Analysis:** Product Performance, Salesperson Performance, Shipment Growth Analysis
- **Executive Reporting:** Executive Overview Dashboard, Executive KPI Reporting

---

## 📊 Dashboard Pages

### 1. Executive Overview
Provides a high-level view of organizational performance.
- **KPIs:** Total Sales, Shipment Count, Year-to-Date Sales, Previous Year Sales
- **Insights:** Sales trends, Shipment trends, Top products, Business performance summary

### 2. Time Intelligence Analysis
Focuses on period-based business analysis.
- **KPIs:** Sales, YTD Sales, QTD Sales, Growth %
- **Analysis:** Current vs. YTD Performance, Current vs. QTD Performance, Revenue by Category

### 3. Salesperson Performance
Evaluates individual sales contributions.
- **Analysis:** Sales by salesperson, Shipment performance, Shipment growth ranking, Performance comparison

### 4. Product Performance Analysis
Measures product contribution and growth.
- **Analysis:** Shipment volume by product, Product growth trends, Product comparison analysis

### 5. Historical Performance Analysis
Compares current performance against historical periods.
- **Analysis:** Current Month vs. Previous Month, Current Month vs. N-Month Period, Shipment growth trends

### 6. Year-over-Year Analysis
Measures business growth against prior years.
- **Analysis:** Current Sales vs. Previous Year Sales, Revenue by Location, Growth Analysis

### 7. Moving Average Analysis
Identifies underlying sales trends by smoothing short-term fluctuations.
- **Analysis:** Moving Average Trend, Sales Trend Comparison, Trend Stability Assessment

### 8. Executive Dashboard
Provides a consolidated executive-level reporting view.
- **Includes:** Sales Trends, Product Performance, Revenue Distribution, YTD Analysis, Comparative Performance Metrics

---

## 🧮 Key DAX Concepts Demonstrated

This project demonstrates practical application of:
- `CALCULATE()` & `DIVIDE()`
- `TOTALYTD()`, `DATESYTD()`, & `SAMEPERIODLASTYEAR()`
- Moving Average Measures & Growth Measures
- Context Transition & Filter Context

---

## 💡 Business Insights Generated

The dashboard enables stakeholders to:
- Monitor organizational sales performance.
- Identify top-performing products.
- Evaluate salesperson effectiveness.
- Analyze location-based revenue distribution.
- Detect performance trends over time.
- Compare current performance against historical periods.
- Support strategic decision-making through executive reporting.

---

## 🧠 Skills Demonstrated

- **BI & Visualization:** Power BI, Dashboard Design, Executive Reporting, Visual Analytics, KPI Development
- **Data Engineering & Modeling:** Data Modeling, Dimensional Modeling, Star Schema Implementation, Calendar Table Design, Data Management
- **Analytics & DAX:** DAX Development, Time Intelligence, Data Analytics, Trend Analysis, Comparative Analysis, Performance Analysis

---

## 📁 Repository Structure

```text
Sales-Intelligence-Analytics/
│
├── PowerBI File/
│   └── Evans Kipkirui - Sales Intelligence Dashboard.pbix    
│
├── Data/
│   ├── Shipments Table.xlsx
│   ├── Products Table.xlsx
│   ├── Sales Person Table.xlsx
│   └── Calendar Table.xlsx    
│
├── Screenshots/
│   ├── Executive Overview.png
│   ├── Time Intelligence Analysis.png
│   ├── Salesperson Performance.png
│   ├── Product Performance Analysis.png
│   ├── Historical Performance Analysis.png
│   ├── Year-over-Year Analysis.png
│   ├── Moving Average Analysis.png
│   └── Executive Dashboard.png  
│
└── README.md
```

---

## 👤 Author

**Evans Kipkirui**  
Data Analyst  

**Skills:**  
Power BI, SQL, Excel, Data Analysis, Business Intelligence, Data Visualization.  
**Email:**  evanskipkirui202@gmail.com  
**LinkedIn:** https://www.linkedin.com/in/evans-kipkirui-7aba982bb/  
**GitHub:** https://github.com/evanskipkirui202
