# 📊 Sales Performance Dashboard – Power BI

## 📌 Project Overview
The Sales Performance Dashboard is an interactive Business Intelligence solution built using Power BI.  
This dashboard helps analyze sales trends, regional performance, customer segments, and product category insights using advanced DAX calculations and interactive visualizations.

The project demonstrates:
- Data cleaning and modeling
- DAX measures
- Time intelligence analysis
- Interactive dashboard design
- Business performance reporting

---

# 🛠️ Tools & Technologies Used

- Power BI Desktop
- DAX (Data Analysis Expressions)
- Microsoft Excel
- Data Visualization Techniques
- GitHub

---

# 📂 Dataset Information

The dataset contains:
- Order Details
- Sales Data
- Product Categories
- Customer Segments
- Regional Information
- Shipping Details

---

# 📈 Dashboard Features

## KPI Cards
- Total Sales
- Previous Year Sales
- YoY Growth %
- MoM Growth %
- Rolling Average

## Trend Analysis
- Monthly Sales Trend Line Chart

## Regional Analysis
- Region-wise Sales Comparison

## Product Analysis
- Product Category Treemap

## Interactive Filters
- Region Filter
- Category Filter
- Segment Filter
- Year Filter

---

# 🧠 DAX Measures Implemented

```DAX
Total Sales =
SUM(Sales[Sales])

Previous Year Sales =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(DateTable[Date])
)

YoY Growth % =
DIVIDE(
    [Total Sales] - [Previous Year Sales],
    [Previous Year Sales]
)

MoM Growth % =
VAR PrevMonth =
    CALCULATE(
        [Total Sales],
        DATEADD(DateTable[Date], -1, MONTH)
    )
RETURN
DIVIDE(
    [Total Sales] - PrevMonth,
    PrevMonth
)

Rolling Avg =
AVERAGEX(
    DATESINPERIOD(
        DateTable[Date],
        MAX(DateTable[Date]),
        -3,
        MONTH
    ),
    [Total Sales]
)
```

---

# 📊 Key Business Insights

- West region generated the highest sales revenue.
- Technology category contributed maximum revenue.
- Sales peaked during November.
- YoY Growth reached 46.90%.
- Consistent sales growth observed in the final quarter.

---

# 🎨 Dashboard Design

## Color Palette
| Purpose | Hex Code |
|---|---|
| Primary Blue | #118DFF |
| Dark Blue | #1F3A5F |
| Light Blue | #D9ECFF |
| Dashboard Background | #F5F7FA |
| Text Color | #2B2B2B |

---

# 🖼️ Dashboard Preview

## Main Dashboard
![Dashboard Screenshot](Screenshots/Dashboard_Full.png)

---

# 📁 Project Structure

```text
Sales_Performance_Dashboard/
│
├── PBIX/
│   └── Sales_Performance_Dashboard.pbix
│
├── Dataset/
│   └── train.xlsx
│
├── Screenshots/
│   └── Dashboard_Full.png
│
├── Assets/
│   ├── DAX_Measures.txt
│   ├── Color_Palette.txt
│   └── Dashboard_Thumbnail.png
│
└── README.md
```

---

# 🚀 Future Improvements

- Add Profit Analysis Dashboard
- Add Forecasting Visuals
- Add Drill-through Reports
- Integrate SQL Database
- Add Customer Retention Analysis

---

# 👨‍💻 Author

## Atharva Khachane

### Connect With Me
- LinkedIn: https://www.linkedin.com/in/atharva-khachane-7272ba25b/
- GitHub: https://github.com/AtharvaPKhachane

---
