# 08 - Power Pivot and DAX

**Course lesson:** 15 (Power Pivot)

> Screenshots in this folder come from the **course's output workbooks**, opened in Excel. They show what the
> lesson covers.

## What the lesson covered

- Loading several related tables into the Excel **Data Model** and linking them (a customer table, product table,
  store table, date table and a sales fact table).
- Building pivot tables across those linked tables.
- Writing **DAX** measures, including time intelligence such as "same period last year" and "previous month".

## Screenshots

Both are screenshots taken in Excel, including the PivotTable Fields pane.

**Pivot tables from the Data Model:** net revenue by month, net revenue by gender, total sales by quarter and
profit margin by category. The field list on the right shows the `Gender` field from the Customers table
(source: course Power Pivot output workbook)

![Power Pivot summary](images/lesson15-power-pivot-summary-excel.png)

**Time intelligence with DAX:** total sales next to the same period last year, by month, by weekday and by year,
and a separate pivot comparing each month with the previous month. The values area shows the `Total Sales` and
`Samer Period Last Year` measures (the spelling is from the course file)
(source: course Power Pivot output workbook)

![Time intelligence DAX](images/lesson15-time-intelligence-dax-excel.png)

## Business application

Real business data lives in many tables. Power Pivot lets an analyst combine them and calculate year-on-year or
month-on-month comparisons without copying data between sheets. The same ideas carry over to Power BI.

## What I learned

Relationships between tables replace many lookups, and a DAX measure is calculated in the context of whatever the
pivot table is showing. Power Pivot is the step between Excel and Power BI.
