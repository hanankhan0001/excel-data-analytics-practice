# 01 - Essential Formulas

**Course lessons:** 1 (Introduction), 2 (Data entry), 3 (Essential formulas)

In these lessons I learned how to enter data and use the basic formulas that most spreadsheets rely on:
`SUM`, `AVERAGE`, `MAX` and `MIN`, plus a percentage and a pass/fail check.

## What the formulas do

| Formula | Purpose |
|---|---|
| `=SUM(C2:E2)` | Total marks across three subjects |
| `=MAX(C2:E2)` / `=MIN(C2:E2)` | Highest and lowest subject mark |
| `=AVERAGE(C2:E2)` | Average mark |
| `=SUM(F2/350*100)` | Percentage of the total possible marks |
| `=IF(I2>=35,"Pass","Fail")` | Pass or fail from the percentage |

## Screenshots

**Student marks with total, max, min, percentage and pass/fail** (source: my practice workbook, `student-marks-and-discounts.xlsx`)

![Student marks sheet](images/book1-student-marks-mine.png)

**Essential formulas sheet** (source: course workbook)

![Essential formulas](images/lesson3-essential-formulas-course.png)

## Business application

The same pattern, a row total, an average and a threshold check, is used in sales reports (monthly totals and
targets) and HR sheets (attendance or performance scores).

## What I noticed

In my sheet the percentage divides by a typed-in 350. A better version would point to a cell that holds the
maximum marks, so the formula still works if the maximum changes. `SUM` is also not needed around a single
division. I kept the file as I made it.

## What I learned

Basic formulas work on ranges (`C2:E2`), and one formula can be copied down a whole column.
