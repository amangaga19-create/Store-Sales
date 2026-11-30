# 🛒 Superstore Sales Dashboard \| Power BI

An interactive **Superstore Sales Dashboard** built using Microsoft
Power BI to analyze sales performance, profit, customers, products, and
regional business trends.

The dashboard presents key business metrics through KPI cards, charts,
and interactive filters, helping users explore sales data and make
data-driven decisions.

## 📊 Dashboard Preview

![Superstore Sales Dashboard](images/superstore-dashboard.png)

> **Note:** Add your dashboard screenshot to the repository at
> `images/superstore-dashboard.png` so it appears here on GitHub.

## 🎯 Project Objectives

-   Analyze overall sales, profit, orders, and quantity.
-   Understand sales performance across cities and regions.
-   Identify profitable product categories and states.
-   Track monthly sales and profit trends.
-   Explore customer segments and regional performance.
-   Present business data in a clear and interactive dashboard.

## 📌 Dashboard Highlights

The dashboard includes the following KPI cards and visualizations:

### Key Performance Indicators (KPIs)

  KPI               Description
  ----------------- ------------------------------
  Total Quantity    Total number of units sold
  Total Orders      Number of distinct orders
  Total Customers   Number of distinct customers
  Total Profit      Overall profit generated

### Visualizations

  Visualization         Purpose
  --------------------- ----------------------------------------------
  Sales by City         Compares sales across leading cities
  Profit by Region      Compares profit across geographical regions
  Profit by State       Shows each state's contribution to profit
  Monthly Sales Trend   Tracks sales performance throughout the year
  Category Profit       Compares profit across product categories

### Interactive Filters

-   **Year** -- Filter the dashboard by year.
-   **Region** -- Explore individual sales regions.
-   **Segment** -- Compare Consumer, Corporate, and Home Office
    customers.

## 🗂️ Dataset Information

**Dataset:** Sample Superstore

The supplied Excel workbook contains three sheets:

  -----------------------------------------------------------------------
  Sheet                               Description
  ----------------------------------- -----------------------------------
  Orders                              Order, customer, product, sales,
                                      quantity, discount, and profit
                                      details

  Returns                             Returned order information

  People                              Regional manager information
  -----------------------------------------------------------------------

The Orders sheet contains **9,994 rows and 21 columns**.

Important fields include:

-   Order ID
-   Order Date
-   Ship Date
-   Ship Mode
-   Customer ID
-   Customer Name
-   Segment
-   Country
-   City
-   State
-   Postal Code
-   Region
-   Product ID
-   Category
-   Sub-Category
-   Product Name
-   Sales
-   Quantity
-   Discount
-   Profit

## 🛠️ Tools & Technologies

-   **Microsoft Power BI Desktop** -- Dashboard development and data
    visualization
-   **Power Query** -- Data cleaning and transformation
-   **DAX** -- Measures and calculations
-   **Microsoft Excel** -- Source dataset

## ⚙️ Project Workflow

1.  **Data Collection:** Imported the Sample Superstore Excel dataset.
2.  **Data Cleaning:** Reviewed column names, data types, missing
    values, and data quality in Power Query.
3.  **Data Transformation:** Prepared the data for analysis and
    reporting.
4.  **Data Modeling:** Connected relevant tables where required.
5.  **DAX Calculations:** Created measures for key performance
    indicators.
6.  **Visualization:** Designed KPI cards, bar charts, a regional profit
    chart, a state-level doughnut chart, and a monthly trend chart.
7.  **Dashboard Design:** Added slicers, formatting, and a consistent
    visual theme.
8.  **Analysis:** Used the dashboard to explore sales and profitability
    patterns.

## 📈 Example DAX Measures

The following are example measures you can use or adapt in Power BI.
Check your table and column names before using them.

``` dax
Total Sales = SUM(Orders[Sales])

Total Profit = SUM(Orders[Profit])

Total Quantity = SUM(Orders[Quantity])

Total Orders = DISTINCTCOUNT(Orders[Order ID])

Total Customers = DISTINCTCOUNT(Orders[Customer ID])

Profit Margin =
DIVIDE([Total Profit], [Total Sales], 0)
```

Format Profit Margin as a percentage in Power BI.

## 💡 Business Questions This Dashboard Helps Answer

-   Which cities generate the highest sales?
-   Which regions contribute the most profit?
-   Which states contribute to overall profitability?
-   How do sales change from month to month?
-   Which product categories generate the highest profit?
-   How do different customer segments perform?
-   How does performance change when a year or region is selected?

## 🚀 How to Open the Project

1.  Download or clone this repository.
2.  Install **Microsoft Power BI Desktop**.
3.  Open the `.pbix` dashboard file.
4.  If Power BI asks for the source file, locate the supplied
    `sample_-_superstore.xls` workbook.
5.  Apply the data source changes if needed.
6.  Select **Refresh** to load the latest data.
7.  Explore the dashboard using the available slicers.

## 📁 Suggested Repository Structure

``` text
Superstore-Sales-Dashboard/
│
├── README.md
├── Superstore Sales Dashboard.pbix
├── sample_-_superstore.xls
│
└── images/
    └── superstore-dashboard.png
```

## 🔍 Key Learning Outcomes

Through this project, I practised:

-   Importing Excel data into Power BI.
-   Cleaning and transforming data using Power Query.
-   Creating DAX measures.
-   Building interactive dashboards.
-   Working with KPI cards, charts, and slicers.
-   Analyzing sales and profit performance.
-   Presenting business insights through data visualization.

## 👩‍💻 Author

**Jasmeen**

BCA -- Artificial Intelligence & Machine Learning

## ⭐ Support

If you find this project useful, consider giving this repository a ⭐ on
GitHub.

------------------------------------------------------------------------

**Project:** Superstore Sales Dashboard\
**Domain:** Data Analytics \| Business Intelligence\
**Tool:** Microsoft Power BI
