# 06 - Lookup and Summary Formulas

**Course lesson:** 13 (31 Excel formulas)

My Lesson 13 workbook has 21 sheets, one per formula or group of formulas: FREQUENCY, INDEX and MATCH, LOOKUP,
VLOOKUP, HLOOKUP, SUMIF, SUMIFS, COUNTIF, COUNTIFS, COUNTA and COUNTBLANK, AVERAGEIF and AVERAGEIFS, SUBTOTAL,
SUMPRODUCT, IF, AND/OR, nested IF, LEFT/MID/RIGHT/FIND, REPT, SUBSTITUTE, and the loan functions
PMT, IPMT, PPMT, PV and FV. Below are the ones I want to highlight.

All screenshots in this folder are from **my practice workbook**.

## Lookups

```
=VLOOKUP($H$1,LIST1,ROW(),0)
=INDEX(A2:E9,MATCH(G3,A2:A9,0),MATCH(H2,A2:E2,0))
```

`VLOOKUP` finds an account number and returns a value from its row. Using `ROW()` as the column number lets me copy
the formula down to return each field in turn. `INDEX` with two `MATCH` formulas looks up a value by both a row
label and a column label.

![VLOOKUP](images/lesson13-vlookup-mine.png)

![INDEX and MATCH](images/lesson13-index-match-mine.png)

## Summing and counting with conditions

```
=SUMIF($B$2:$B$13,E1,$C$2:$C$13)
=SUMIFS($D$2:$D$13,$B$2:$B$13,$F2,$C$2:$C$13,G$1)
=COUNTIF($B$2:$B$13,F2)
=COUNTIFS($B$2:$B$13,$F2,$C$2:$C$13,G$1)
```

`SUMIF` and `COUNTIF` use one condition. `SUMIFS` and `COUNTIFS` use several. In the transactions example, one
formula gives the debit and credit total for each payment type (Online, Cash, Debit Card).

![SUMIFS](images/lesson13-sumifs-mine.png)

![COUNTIFS](images/lesson13-countifs-mine.png)

![SUMIF](images/lesson13-sumif-mine.png)

![COUNTIF](images/lesson13-countif-mine.png)

## Counting cells and totals of visible rows

```
=COUNTA(C3:U15)
=SUBTOTAL(4,D2:D13)
```

`COUNTA` counts filled cells and `COUNTBLANK` counts empty ones (used for a seminar seat-booking sheet).
`SUBTOTAL` gives totals that respect filters; the first number selects the calculation (4 is the maximum).

![COUNTA and COUNTBLANK](images/lesson13-counta-countblank-mine.png)

![SUBTOTAL](images/lesson13-subtotal-mine.png)

## Text functions

```
=LEFT(A2,6)
```

`LEFT`, `MID`, `RIGHT` and `FIND` split a city-and-pincode text into separate parts.

![Text functions](images/lesson13-left-mid-right-find-mine.png)

## Business application

- Finance: totals by payment type, loan payments with PMT, IPMT and PPMT.
- Sales: units and revenue by region or product with SUMIFS and COUNTIFS.
- Data cleaning: splitting codes and combining fields with text functions.
- Reporting: pulling a record from a big table by its ID with VLOOKUP or INDEX/MATCH.

## What I learned

`SUMIFS` and `COUNTIFS` replace many manual filters. Locking cells with `$` is what lets one formula be copied across
a whole table. `INDEX/MATCH` can look in any direction, which is where `VLOOKUP` is limited.
