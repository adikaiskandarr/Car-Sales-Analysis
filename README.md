# Car Sales Analysis | Power BI

**Sales Performance & Business Intelligence Dashboard**

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![DAX](https://img.shields.io/badge/DAX-Measures-blue)
![Project](https://img.shields.io/badge/Type-Portfolio%20Project-green)

## 1. Project Overview

This project focuses on analyzing historical car sales data to evaluate business performance, identify sales trends, and uncover meaningful business insights.

Using **Microsoft Power BI**, I developed an interactive dashboard to monitor key performance indicators (KPIs), including total sales revenue, average selling price, and the number of cars sold.

The analysis explores sales performance across different time periods, car companies, body styles, colors, and dealer regions. It also provides transaction-level information for more detailed analysis.

The main goal is to transform sales records into meaningful insights that can support business monitoring and data-driven decision-making.

## 2. Business Background

A car dealership manages multiple vehicle brands, models, and body styles across different dealers and geographical regions.

Management needs an effective way to monitor sales performance, compare revenue across product categories, evaluate sales trends, and identify high-performing companies and dealer regions.

Without a centralized reporting solution, analyzing sales performance across different dimensions and time periods can become challenging.

This project addresses that need by developing an interactive Power BI dashboard that consolidates key sales metrics and enables users to explore historical business performance.

## 3. Project Objectives

### Main Objective

To develop an interactive Power BI dashboard that analyzes historical car sales performance, identifies significant sales trends, and provides actionable business insights to support data-driven decision-making.

### Specific Objectives

1. Monitor overall sales performance through KPIs such as total sales revenue, average selling price, and number of cars sold.
2. Evaluate sales performance using Month-to-Date (MTD), Year-to-Date (YTD), and Year-over-Year (YOY) comparisons.
3. Identify sales patterns across car companies, models, body styles, and colors.
4. Analyze geographical sales distribution across dealer regions.
5. Develop interactive visualizations and transaction-level reports to support detailed sales analysis.
6. Translate analytical findings into potential business recommendations.

## 4. Dataset Overview

The dataset contains historical car sales transactions covering January 2022 to December 2023.

| Dataset Information | Details |
|---|---:|
| Total Records | 23,906 |
| Total Columns | 16 |
| Car Companies | 30 |
| Car Models | 154 |
| Dealers | 28 |
| Dealer Regions | 7 |
| Body Styles | 5 |
| Car Colors | 3 |
| Date Range | January 2022 – December 2023 |

### Key Dataset Attributes

- **Transaction Information:** Car ID, Date
- **Customer Information:** Customer Name, Gender, Annual Income, Phone
- **Product Information:** Company, Model, Engine, Transmission, Color, Body Style
- **Dealer Information:** Dealer Name, Dealer Number, Dealer Region
- **Sales Information:** Price

### Data Source

The dataset was obtained from an online learning resource associated with a YouTube tutorial.

It was provided in a pre-cleaned format and used as the foundation for this independent analytical project.

### Data Validation

Before importing the dataset into Power BI, I inspected its structure and reviewed its basic data quality.

Validation activities included:

- Checking the total number of records and columns.
- Checking for duplicate transaction records.
- Verifying Car ID uniqueness.
- Reviewing missing values.
- Checking the date range and relevant data fields.

The validation identified no duplicate rows, all 23,906 Car IDs were unique, and one missing value was identified in the Customer Name column.

## 5. Data Preparation

Since the dataset was already provided in a pre-cleaned format, the project focused on data inspection and validation rather than performing the original data-cleaning process.

The preparation stage involved reviewing the dataset structure, checking data completeness, and understanding the available fields to ensure they were suitable for the intended analysis.

The validated dataset was then imported into Power BI for data modelling and dashboard development.

## 6. Data Modelling

A dedicated Calendar Table was created using DAX to support time-based analysis and time-intelligence calculations.

### Calendar Table

```dax
Calendar Table =
CALENDAR(
    MIN(car_data[Date]),
    MAX(car_data[Date])
)
```

The following calculated columns were created:

**Month**

```dax
Month =
FORMAT('Calendar Table'[Date], "MMMM")
```

**Week**

```dax
Week =
WEEKNUM('Calendar Table'[Date])
```

**Year**

```dax
Year =
YEAR('Calendar Table'[Date])
```

### Relationship Configuration

A One-to-Many relationship was established between the Calendar Table and the car sales transaction table.

| Configuration | Details |
|---|---|
| Fact Table | car_data |
| Date Dimension | Calendar Table |
| Cardinality | One-to-Many (1:*) |
| Cross-Filter Direction | Single |
| Relationship Status | Active |

The Calendar Table serves as the date dimension for time-intelligence calculations, including MTD, YTD, and previous-year comparisons.

## 7. DAX Measures Development

DAX was used to develop key performance indicators, time-intelligence calculations, comparison metrics, and dynamic visual enhancements.

### A. Base Measures

- Total Sales
- Average Price
- Cars Sold

### B. Time-Intelligence Measures

- MTD Total Sales
- MTD Average Price
- MTD Cars Sold
- YTD Total Sales
- YTD Average Price
- YTD Cars Sold
- PYTD Total Sales
- PYTD Average Price
- PYTD Cars Sold

### C. Performance Comparison Measures

- Sales Difference
- Average Price Difference
- Cars Sold Difference
- YOY Sales Growth
- YOY Average Price Growth
- YOY Cars Sold Growth

### D. Additional DAX Implementation

- Conditional Formatting Measures
- Maximum Point Identification for Weekly Sales Trend
- Dynamic KPI Card Formatting

### DAX Functions Used

`SUM()`, `COUNT()`, `FORMAT()`, `CALCULATE()`, `TOTALMTD()`, `TOTALYTD()`, `SAMEPERIODLASTYEAR()`, `MAXX()`, `ALLSELECTED()`, `IF()`, and `DIVIDE()`.

These measures allow the dashboard to calculate sales performance, compare historical periods, and display relevant metrics based on the selected filter context.

## 8. Business Questions

The analysis was designed to address the following business questions.

### Sales Performance Analysis

1. How is overall sales revenue performing year-over-year?
2. How many vehicles have been sold?
3. What is the average selling price of vehicles?
4. How has sales volume changed compared to the previous year?
5. Which weeks record the highest and lowest sales revenue?
6. How much revenue and how many vehicles have been sold within the selected month and year?

### Product Performance Analysis

7. Which body style contributes the most to total sales revenue?
8. Which car color contributes the most to total sales revenue?
9. Which car companies generate the highest sales revenue?
10. How do different companies compare in terms of sales volume and average selling price?

### Geographical Performance Analysis

11. Which dealer region records the highest sales revenue and number of cars sold?
12. How is sales performance distributed geographically across dealer regions?
13. Which companies contribute the most to overall sales revenue?

## 9. Dashboard Development

The Power BI dashboard consists of two main pages.

### Page 1: Sales Overview

The Overview page provides a high-level summary of the dealership's sales performance.

**Key Components**

- YTD Total Sales
- YTD Average Price
- YTD Cars Sold
- MTD Performance Indicators
- YOY Growth Indicators
- YTD Weekly Sales Trend
- YTD Sales by Body Style
- YTD Sales by Color
- YTD Cars Sold by Dealer Region
- Company-wise Sales Performance

**Interactive Filters**

- Body Style
- Dealer Name
- Transmission
- Engine

This page enables users to monitor overall performance and explore sales trends across different product and geographical dimensions.

![Car Sales Overview Dashboard](Images/Car_Sales_Overview.png)

### Page 2: Sales Details

The Details page provides transaction-level information for more detailed sales analysis.

**Displayed Information**

- Car ID
- Date
- Customer Name
- Dealer Name
- Company
- Color
- Model
- Total Sales

Data bars are incorporated into the Total Sales column to provide a visual comparison of individual transaction values.

The page also includes interactive filters and navigation to facilitate data exploration.

![Car Sales Details Dashboard](Images/Car_Sales_Details.png)

## 10. Key Business Insights

The following findings are based on the 2022–2023 dataset, with 2023 used as the primary comparison period.

### Insight 1: Sales Revenue Increased by 23.59%

Total sales revenue increased from approximately **$300.34 million in 2022** to **$371.19 million in 2023**.

This represents a year-over-year increase of **23.59%**.

### Insight 2: Sales Volume Increased While Average Selling Price Declined Slightly

| Metric | 2022 | 2023 | YOY Change |
|---|---:|---:|---:|
| Cars Sold | 10,645 | 13,261 | +24.57% |
| Average Price | $28,214 | $27,991 | -0.79% |

The increase in sales revenue was accompanied by higher sales volume, while the average selling price experienced a slight decline.

This suggests that revenue growth was more closely associated with increased sales volume than higher average selling prices.

### Insight 3: SUV Generated the Highest Sales Revenue Among Body Styles

SUV recorded approximately **$99.89 million** in sales revenue, representing **26.91%** of total 2023 sales revenue.

It also recorded the highest sales volume among the five body styles, with **3,728 vehicles sold**.

### Insight 4: Pale White Was the Leading Car Color by Sales Revenue

Pale White contributed approximately **47.02%** of total 2023 sales revenue, representing **6,365 vehicles sold**.

It was followed by Black and Red.

### Insight 5: Chevrolet Recorded the Highest Company Sales Revenue

Chevrolet generated approximately **$27.11 million** in 2023 sales revenue, contributing around **7.30%** of total sales.

It also recorded the highest number of vehicles sold among the car companies, with **1,043 units**.

### Insight 6: Austin Was the Highest-Performing Dealer Region by Sales Revenue

Austin generated approximately **$65.04 million** in sales revenue, accounting for **17.52%** of total 2023 sales revenue.

Janesville followed with approximately **$58.73 million**.

### Insight 7: December Recorded the Highest Monthly Sales Revenue

December recorded approximately **$54.28 million** in sales revenue from **1,921 vehicles sold** in 2023.

This represents the highest monthly sales revenue within the analyzed year.

## 11. Business Recommendations

Based on the analytical findings, the following recommendations could be considered by management.

| Key Finding | Business Recommendation |
|---|---|
| Sales revenue increased by 23.59%. | Evaluate the sales strategies contributing to revenue growth and identify opportunities to sustain performance. |
| Sales volume increased while average selling price declined. | Review pricing strategies and product mix to better understand changes in average selling price. |
| SUV generated the highest sales revenue. | Evaluate SUV inventory allocation based on its observed sales performance. |
| Pale White recorded the highest sales contribution. | Consider observed color demand when planning future vehicle purchases. |
| Chevrolet recorded the highest company sales revenue. | Investigate factors contributing to Chevrolet's strong performance and assess whether similar practices could be applied to other brands. |
| Austin recorded the highest regional sales revenue. | Examine Austin's sales performance and identify opportunities to improve lower-performing regions. |
| December recorded the highest monthly sales revenue. | Investigate year-end sales patterns and evaluate opportunities for future seasonal sales campaigns. |

These recommendations are intended to guide further business investigation and planning. They do not establish causation or guarantee improvements in profitability.

## 12. Project Limitations

Several limitations should be considered when interpreting the findings.

1. The dataset covers only two years, limiting long-term trend analysis.
2. Purchase costs and operating expenses are unavailable, so profitability and profit margins cannot be calculated.
3. Inventory information is unavailable, limiting stock management analysis.
4. Marketing campaign data is unavailable, preventing evaluation of promotional effectiveness.
5. Customer satisfaction and purchasing motivations cannot be determined from the available dataset.

These limitations highlight opportunities for further analysis if additional business data becomes available.

## 13. Conclusion

This project demonstrates how Microsoft Power BI can transform historical car sales records into an interactive business intelligence dashboard.

Through data modelling, DAX calculations, time-intelligence measures, and interactive visualizations, the dashboard provides insights into sales revenue, average selling price, sales volume, product performance, company performance, and geographical sales distribution.

The analysis identified several important findings, including a 23.59% increase in annual sales revenue, stronger sales volume, SUV as the leading body style, Chevrolet as the highest-revenue company, and Austin as the highest-revenue dealer region.

Overall, this project strengthened my practical understanding of data analytics and business intelligence, particularly in connecting technical analysis with business questions, insights, and recommendations.

## 14. Project Development Approach

This is an independent portfolio project developed using a pre-cleaned car sales dataset obtained from an online learning resource.

The tutorial served as a learning reference during the initial development process. I independently worked on the Power BI data model, developed DAX measures, designed the dashboard, explored the dataset, interpreted the findings, and formulated business recommendations.

The project was developed to demonstrate my practical understanding of data analytics, business intelligence, and data-driven decision-making.

---

**Tools & Technologies:** Microsoft Power BI Desktop | DAX

**Project Category:** Data Analytics | Business Intelligence | Sales Performance Analysis
