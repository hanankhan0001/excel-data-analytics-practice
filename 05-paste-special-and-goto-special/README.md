# 05 - Paste Special and Go To Special

**Course lesson:** 12 (Paste Special and Go To Special)

> Screenshots in this folder come from the **course workbook**. I did not edit this lesson's file myself, so they
> show what the lesson covers, not my own work.

## What the lesson covered

**Paste Special:** paste only values, formats or formulas, or do a calculation while pasting. The sheets use
simple formulas such as `=E2*20%` (a 20% bonus) and `=AND(D2="MIS EXECUTIVE")`.

**Go To Special:** select cells by type instead of by position:

- **Blanks:** find and fill the empty cells in a column.
- **Row differences / column differences:** highlight cells that differ from the rest of the row or column.
- **Visible cells only:** copy or total only the rows left after a filter, using `SUBTOTAL`.

## Screenshots

**Row differences** (the highlighted cells do not match their row)

![Row differences](images/lesson12-row-differences-course.png)

**Column differences**

![Column differences](images/lesson12-column-differences-course.png)

**Visible cells with SUBTOTAL** (totals for the rows that remain after filtering)

![Visible cells subtotal](images/lesson12-visible-cells-subtotal-course.png)

## Business application

Cleaning a messy export: fill the blanks, spot the odd values out, and total only the filtered rows so a report
matches what is on the screen.

## What I learned

`SUBTOTAL` ignores filtered-out rows, while `SUM` does not. Go To Special saves time when a sheet has many blanks.
