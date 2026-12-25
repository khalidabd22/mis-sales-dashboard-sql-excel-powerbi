# MIS Sales Reporting: SQL, Excel and Power BI

A complete reporting solution that turns a raw order export into validated data, an Excel dashboard, a monthly management report and an interactive Power BI report.

> **Portfolio demonstration.** All companies, people and figures shown are fictional.

![Power BI sales overview](powerbi-overview.png)

## Business Challenge

Order exports often contain duplicate rows, mixed date formats, misspelled names and amounts stored as text. Reports prepared by hand take hours, and different files show different totals.

## Solution

**Raw export → MySQL → Data validation → Excel and Power BI**

| Tool | Role in the project |
|---|---|
| **MySQL** | Stores and cleans the data, applies the business rules and answers 15 business questions |
| **Excel** | Interactive dashboard and a printable monthly management report |
| **Power BI** | Data model, DAX measures and a three-page interactive report |

The project covers 2,474 orders over 23 months, for 40 customers, 12 products, 4 regions and 6 salespeople.

## Key Performance Indicators

Net sales · Gross profit · Gross margin · Growth on last year · Average order value · Target achievement · On-time delivery · Returned or cancelled orders · Pending payments · Overdue payments

## SQL

- **DDL:** normalized tables with primary keys, foreign keys, check constraints and indexes
- **DML:** loading, cleaning and correcting 2,515 raw rows inside a transaction
- **Analysis:** joins, common table expressions, window functions, ranking, running totals, Pareto and RFM analysis
- **Automation:** stored procedures, a function and a trigger that records order changes
- **Security:** a read-only role for reporting users
- **Views:** one place for every business rule, used by Power BI

![SQL analysis](sql-analysis.png)

## Data Validation

Twelve automatic checks run in MySQL and eleven live checks run in Excel. They cover duplicates, missing values, dates, prices, customers, products and totals. Rows that cannot be corrected are stored with a reason instead of being deleted.

![SQL data validation](sql-validation.png)
![Excel data validation](excel-validation.png)

## Excel

- Filters for year, region, category and salesperson
- Eight key figures, with a comparison to the same period of last year
- Key findings and recommended actions written automatically from the data
- A two-page monthly report for any month, ready to print ([sample report](sample-report.pdf))
- Live formulas only, without macros

![Excel dashboard](dashboard.png)
![Monthly report](monthly-report.png)
![Monthly report, second page](monthly-report-2.png)

## Power BI

- Star schema with a calendar table and one-to-many relationships
- 21 DAX measures, including growth, year to date, moving average, targets and ranking
- Power Query steps with defined data types
- Sample DAX queries for checking the figures
- Three pages: Sales Overview, Delivery and Payments, and Data Quality

![Delivery and payments](powerbi-delivery.png)
![Power BI data model](data-model.png)

## Data Cleaning: Before and After

![Raw data](raw-data.png)
![Clean data](clean-data.png)
![Data cleaning log](cleaning-log.png)

## Control Totals

| Year | Orders | Net sales | Gross profit |
|---|---|---|---|
| 2025 | 1,218 | $1,071,146.95 | $362,302.95 |
| 2026 (to 30 November) | 1,256 | $1,191,117.20 | $402,072.20 |

The totals are identical in MySQL and Excel, and the Power BI report is built on the same validated orders.

## Definitions

- **Net sales:** quantity x unit price x (1 - discount), excluding cancelled and returned orders
- **On-time delivery:** deliveries on or before the promised date, divided by all deliveries
- **Pending payments:** payment terms of 30 days from the order date

## Tools

MySQL 8 · Microsoft Excel · Power BI · DAX · Power Query

## Availability

The workbook, the scripts and the Power BI project are not published in this repository. A live demonstration and an adapted version for your own data are available on request.
