# Sales Pulse 2026 | Excel Sales Dashboard

![Excel](https://img.shields.io/badge/Microsoft%20Excel-Dashboard-217346?logo=microsoft-excel&logoColor=white)
![Analysis](https://img.shields.io/badge/Analysis-PivotTables-1F4E79)
![Year](https://img.shields.io/badge/Year-2026-0A66C2)

## Project Overview

**Sales Pulse 2026** is an interactive sales analysis and dashboard project built in Microsoft Excel using PivotTables, charts, slicers, and a date timeline.

The project turns a structured sales dataset into a single dashboard where users can explore sales performance across time, countries, regions, sales channels, customer types, and product categories. The dashboard is designed to make key business metrics and performance patterns easier to understand without relying on a separate BI platform.

All monetary figures in the dashboard are displayed in USD.

## Dashboard Preview

<img width="1919" height="958" alt="Screenshot 2026-12-31 180951" src="https://github.com/user-attachments/assets/a26a36cc-7b9e-44ff-8bc2-2ff6b79abbde" />


*Add the dashboard screenshot to the `Screenshots` folder using the filename shown above.*

## Dataset

The project uses a sample sales dataset containing **2,707 transaction records** covering **1 January to 30 December 2026**.

| Dataset detail | Coverage |
|---|---:|
| Sales records | 2,707 |
| Countries | 17 |
| Regions | 4 |
| Sales channels | 4 |
| Customer types | 3 |
| Product categories | 5 |
| Products | 20 |

### Key fields

The dataset includes order date, region, country, sales channel, customer type, product category, product, units sold, unit price, discount, and unit cost.

### Raw Data Preview

The source worksheet contains transaction-level records with sales, customer, product, and date attributes. The preview below shows a sample of the original data structure; the complete dataset is available in the `Dataset` folder.

<img width="1919" height="889" alt="Screenshot 2026-12-31 184222" src="https://github.com/user-attachments/assets/0c65a0b8-4e65-4671-98ee-01da27333a5e" />


*The image displays sample rows for illustration and does not replace the full source workbook.*

Additional calculated fields support the analysis:

- **Revenue:** Units Sold × Unit Price × (1 − Discount %)
- **COGS:** Units Sold × Unit Cost
- **Gross Profit:** Revenue − COGS
- **Gross Margin %:** Gross Profit ÷ Revenue
- **Date attributes:** Year, Quarter, Month Number, and Month

## Dashboard Features

### 1. KPI Summary
A quick overview of the main sales metrics:

- **Total Sales:** $645,223.18
- **Gross Profit:** $296,384.25
- **Average Price:** $238.35
- **Units Sold:** 6,698

### 2. Revenue & Gross Profit Trend
A monthly trend chart comparing revenue and gross profit from January to December 2026.

### 3. Revenue by Product Category
A category-level comparison of revenue across Camping, Hiking, Travel, Cycling, and Fitness.

### 4. Top 5 Best Sellers
A view of the five leading products by units sold.

### 5. Revenue by Country
A geographic view showing how revenue is distributed across the countries included in the dataset.

### 6. Interactive Filters
The dashboard includes interactive controls to explore the data by:

- Order Date timeline
- Sales Channel
- Customer Type
- Region

Users can combine filters to focus on a particular segment and see the dashboard update accordingly.

## Tools & Excel Features Used

- Microsoft Excel
- Excel Tables
- PivotTables
- PivotCharts / Excel charts
- Slicers
- Timeline filter
- Excel formulas and calculated fields
- Dashboard layout and data visualization

## Analysis Workflow

1. **Prepare the data:** Organize the transaction-level sales data in an Excel table.
2. **Calculate metrics:** Add calculated fields for revenue, cost of goods sold, gross profit, gross margin, and date attributes.
3. **Summarize with PivotTables:** Build summaries for key metrics, monthly performance, country revenue, product-category revenue, and best-selling products.
4. **Create visualizations:** Use charts and a filled map to present the summarized results.
5. **Build the dashboard:** Arrange KPI cards, charts, and the map in one dashboard view.
6. **Add interactivity:** Connect slicers and the order-date timeline so the report can be explored by different business dimensions.

## Repository Contents

```text
Sales-Pulse-2026/
│
├── Dataset/
│   └── Dataset_Sales26.xlsx
│
├── Screenshots/
│   ├── Sales_Pulse_Dashboard.webp
│   └── Sales_Pulse_Raw_Data_Preview.png
│
├── Sales_Pulse_26.xlsx
└── README.md
```

`Dataset_Sales26.xlsx` contains the source dataset, while `Sales_Pulse_26.xlsx` contains the analysis and interactive dashboard.

## Key Takeaway

This project demonstrates how Excel can be used to transform transaction-level data into an interactive business reporting solution. It brings together formula-based calculations, PivotTable analysis, visual reporting, and interactive filtering to help users explore sales performance from multiple perspectives.

---

**Created by Yash Verma**  
