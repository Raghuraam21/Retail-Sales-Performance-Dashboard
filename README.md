# Retail Sales Performance Dashboard

An interactive retail sales analytics project built using Microsoft Excel, Power BI and DAX to evaluate sales performance, profitability, customer behaviour and regional business trends.

## Dashboard Preview

![Retail Sales Performance Dashboard](Dashboard_Overview.png)

## Project Overview

This project analyses 10,194 transaction records from a fictional retail business to identify revenue trends, profitability challenges and opportunities for business improvement.

The project demonstrates an end-to-end analytics workflow, from data validation and exploratory analysis in Excel to interactive dashboard development in Power BI.

## Business Objectives

- Evaluate overall sales and profitability.
- Identify high-performing product categories.
- Investigate loss-making product subcategories.
- Analyse regional sales distribution.
- Understand monthly sales trends.
- Evaluate customer order behaviour and return rates.

## Tools and Technologies

- Microsoft Excel
- Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- PivotTables
- Git and GitHub

## Dataset

Source: [Tableau Sample Superstore Dataset](https://public.tableau.com/app/learn/sample-data)

| Attribute | Details |
|---|---|
| Transaction records | 10,194 |
| Orders | 5,111 |
| Unique customers | 804 |
| Product categories | 3 |
| Product subcategories | 17 |
| Regions | 4 |
| Returned orders | 296 |
| Data period | 2023–2026 |

The dataset contains three related tables:

- Orders — Transaction-level sales and product information.
- People — Regional manager information.
- Returns — Returned order information.

## Data Cleaning and Validation

The following validation checks were performed using Excel formulas:

| Validation Check | Issues Detected |
|---|---:|
| Missing cells in Orders | 0 |
| Duplicate Row IDs | 0 |
| Invalid shipping dates | 0 |
| Non-positive sales values | 0 |
| Non-positive quantities | 0 |
| Discounts outside 0–100% | 0 |
| Unmatched returned orders | 0 |
| Unmatched regions | 0 |

All 10,194 transaction records were retained.

## Exploratory Data Analysis

Excel PivotTables were created to investigate:

- Category-level sales and profitability
- Subcategory-level profitability
- Regional business performance
- Discount-level sales and profit

## Data Modelling

The following active relationships were established in Power BI:

| From Table | To Table | Relationship |
|---|---|---|
| RetailOrders[Region] | RetailPeople[Region] | Many-to-One |
| RetailOrders[Order ID] | RetailReturns[Order ID] | Many-to-One |

Single-direction cross-filtering was used.

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Sales | 2,326,534.35 |
| Total Profit | 292,296.81 |
| Profit Margin | 12.56% |
| Total Orders | 5,111 |
| Total Customers | 804 |
| Units Sold | Approximately 39,000 |
| Average Order Value | 455.20 |
| Order Return Rate | 5.79% |

## DAX Measures

Eight DAX measures were created to support dynamic dashboard calculations.

### Total Sales

```dax
Total Sales = SUM(RetailOrders[Sales])
```

### Total Profit

```dax
Total Profit = SUM(RetailOrders[Profit])
```

### Profit Margin

```dax
Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)
```

### Total Orders

```dax
Total Orders = DISTINCTCOUNT(RetailOrders[Order ID])
```

### Total Customers

```dax
Total Customers = DISTINCTCOUNT(RetailOrders[Customer ID])
```

### Total Quantity Sold

```dax
Total Quantity Sold = SUM(RetailOrders[Quantity])
```

### Average Order Value

```dax
Average Order Value = DIVIDE([Total Sales], [Total Orders], 0)
```

### Return Rate

```dax
Return Rate =
DIVIDE(
    CALCULATE(
        [Total Orders],
        RetailReturns[Returned] = "Yes"
    ),
    [Total Orders],
    0
)
```

## Dashboard Features

- Eight dynamic KPI cards
- Monthly sales trend analysis
- Category-wise sales comparison
- Subcategory profitability analysis
- Regional sales distribution
- Interactive Year, Region and Segment slicers
- Cross-filtering between visualisations

## Key Business Insights

### 1. Category Performance

| Category | Sales | Profit | Profit Margin |
|---|---:|---:|---:|
| Technology | 839,893.28 | 146,543.38 | 17.45% |
| Furniture | 754,747.76 | 19,730.00 | 2.61% |
| Office Supplies | 731,893.31 | 126,023.44 | 17.22% |

Technology generated the highest sales and profit.

Furniture generated higher sales than Office Supplies but achieved a significantly lower profit margin.

### 2. Loss-Making Subcategories

| Subcategory | Profit/Loss |
|---|---:|
| Tables | -17,753.21 |
| Bookcases | -3,632.07 |
| Supplies | -1,171.39 |

Tables and Bookcases generated a combined loss of 21,385.28, substantially reducing overall Furniture profitability.

### 3. Regional Performance

| Region | Sales Contribution |
|---|---:|
| West | 31.80% |
| East | 29.74% |
| Central | 21.63% |
| South | 16.84% |

The West region generated the highest sales, while the South recorded the lowest contribution.

### 4. Customer Returns

296 out of 5,111 distinct orders were recorded as returned, representing an overall order return rate of 5.79%.

## Business Recommendations

- Investigate pricing, costs and discount practices for Tables and Bookcases.
- Evaluate opportunities to expand profitable Technology products.
- Investigate factors contributing to lower sales in the South region.
- Analyse returned orders to identify opportunities for reducing returns.
- Monitor seasonal sales patterns to support inventory planning.

## Project Files

| File | Description |
|---|---|
| Retail_Sales_Working.xlsx | Excel validation and exploratory analysis |
| Retail_Sales_Dashboard.pbix | Interactive Power BI report and data model |
| Retail_Sales_Dashboard.pdf | Static dashboard export |
| Dashboard_Overview.png | Dashboard preview |
| README.md | Project documentation |

## How to Use

1. Download or clone this repository.
2. Open the Excel workbook to review the data validation and PivotTables.
3. Open the PBIX file using Power BI Desktop.
4. Update the Excel data source path through Data Source Settings if refreshing the report.
5. Use the Year, Region and Segment slicers to explore the dashboard.
6. Alternatively, view the PDF or dashboard screenshot without installing Power BI.

## Dataset Limitations

- The dataset represents a fictional retail business.
- The findings demonstrate analytical techniques and do not represent actual company performance.
- Return information is available at the order level, limiting product-level return analysis.
- Sales and profit are reported as recorded in the Orders table without a separate adjustment for returns.
- The analysis identifies patterns and associations. Further investigation is required to establish their underlying causes.

## Skills Demonstrated

- Data cleaning and validation
- Excel formulas and PivotTables
- Exploratory data analysis
- Data modelling and relationships
- DAX calculations
- KPI development
- Interactive dashboard design
- Business insight generation
- Data storytelling

## Author

**Raghuraam S P**

Aspiring Data Analyst | Computer Science and Engineering Graduate

- [GitHub](https://github.com/Raghuraam21)
- [LinkedIn](https://www.linkedin.com/in/raghuraam-s-p-1b0961348/)
- [Portfolio](https://raghuraam-portfolio.vercel.app/)

## Acknowledgements

The Sample Superstore dataset was sourced from Tableau Public.

AI-assisted guidance was used during project development, troubleshooting and documentation.