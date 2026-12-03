# 07 - Pivot Tables

**Course lesson:** 14 (Pivot Table Masterclass)

Pivot tables summarize thousands of rows into a small table you can rearrange. This lesson was the longest
practice in my Excel folder, with several workbooks.

## What I practiced

| Workbook (my practice) | What it contains |
|---|---|
| GETPIVOTDATA practice | A pivot table of quantity by month and brand (about 28,000 rows of source data) and `GETPIVOTDATA` formulas that pull single values out of it |
| Multiple sheets practice | January and February sales as separate tables, combined in one pivot table |
| Working-hours report | Pivot tables, charts, lookups with `VLOOKUP`, `FIND`, `MID` and `TIMEVALUE`, and a macro (the file is not published here because it contains a macro) |

## GETPIVOTDATA

```
=GETPIVOTDATA("QTY",$N$16,"BRAND",N$12,"MONTH",$M13)
```

This formula reads one value from the pivot table: the quantity (`QTY`) for a chosen brand and month. Unlike a
normal cell reference, it keeps working if the pivot table is rearranged.

**Pivot table of quantity by month and brand, with GETPIVOTDATA results above it** (source: my practice workbook)

![GETPIVOTDATA](images/lesson14-getpivotdata-mine.png)

## Pivot table from several sheets

**Sum of quantity by state for January and February** (source: my practice workbook)

![Multiple sheets pivot](images/lesson14-multiple-sheets-pivot-mine.png)

## Dashboard from pivot tables

The lesson also builds a small dashboard from pivot tables: bar, pie and line charts for sales executives. The
original file also has a slicer, which this preview cannot show.

**Pivot-based dashboard** (source: course workbook)

![Pivot dashboard](images/lesson14-pivot-dashboard-course.png)

## Business application

A sales manager can see revenue or quantity by brand, month, state or sales person without writing a formula per
cell, then drag fields around to answer the next question.

## What I learned

A pivot table needs clean source data with one header row. Grouping, filtering and slicers turn it into an
interactive report, and `GETPIVOTDATA` lets other cells in the sheet reuse its numbers safely.
