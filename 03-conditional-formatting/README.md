# 03 - Conditional Formatting

**Course lesson:** 6 (Conditional formatting)

Conditional formatting changes how a cell looks (colour, icon) based on its value, so patterns stand out
without reading every number.

## What I practiced

- **Cell value rules** on a percentage column: green when above a limit, yellow when below the pass mark
  (greater than, less than, between and equal to).
- **Formula-based rules** that colour a whole row by city. Five rules, one per city, such as
  `=$D2="Mumbai"`. The `$` locks the column so the rule reads the City column for every cell in the row.
- **Icon sets** on a marks table.

## Screenshots

**Highlighting percentages above and below a limit** (source: my practice workbook, `student-marks-and-discounts.xlsx`)

![Percentage highlight](images/book1-percentage-highlight-mine.png)

**Sales rows coloured by city, 1,287 orders** (source: my practice workbook). Only the first rows are shown.

![Sales coloured by city](images/lesson6-sales-colour-by-city-mine.png)

**Icon set on marks** (source: my practice workbook). The icons look different in Excel than in this preview.

![Icon set](images/lesson6-icon-set-mine.png)

## Business application

On a large sales sheet, colouring by city or flagging low and high values lets a manager see the weak spots
in seconds. The same idea is used for overdue invoices, low stock and missed targets.

## What I learned

A formula-based rule can colour a whole row from one column, and the dollar sign (`$D2`) decides what stays fixed
when the rule is applied to the rest of the range.
