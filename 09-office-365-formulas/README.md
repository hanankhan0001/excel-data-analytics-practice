# 09 - Office 365 Formulas

**Course lesson:** 16 (Office 365 and latest formulas)

My workbook has one sheet for each newer function: SWITCH, TEXTJOIN, IFS, MAXIFS and MINIFS, FILTER, SORT, UNIQUE,
XLOOKUP, XMATCH, SEQUENCE and RANDARRAY, plus sheets for Analyze Data and a map chart.

## Formulas with screenshots (source: my practice workbook)

**TEXTJOIN** combines cells into a sentence:

```
=TEXTJOIN(" Sold Quantity ",TRUE,A2:B2)
```

![TEXTJOIN](images/lesson16-textjoin-mine.png)

**IFS** labels a score as Best, Good, Average or Dull:

```
=IFS(B2>=80,"Best",B2>=60,"Good",B2>=40,"Average",B2<40,"Dull")
```

![IFS](images/lesson16-ifs-mine.png)

**MAXIFS** finds the highest value that meets conditions (MINIFS works the same way for the lowest):

```
=MAXIFS($D$2:$D$14,$C$2:$C$14,F2,$B$2:$B$14,$G$1)
```

![MAXIFS](images/lesson16-maxifs-mine.png)

**SWITCH** replaces a long chain of IFs with a lookup list:

```
=SWITCH(B2,$F$2,$G$2,$F$3,$G$3,$F$4,$G$4,$F$5,$G$5)
```

![SWITCH](images/lesson16-switch-mine.png)

## Dynamic array formulas (formulas only)

These newer functions return many results from one formula. My screenshot tool cannot calculate them, so I am
listing the formulas rather than showing images that would display errors:

```
=FILTER(A1:D14,D1:D14>60)              keep only rows where the quantity is above 60
=SORT(A2:D17,4,-1,0)                   sort by the 4th column, largest first
=UNIQUE(A2:D11,0,0)                    remove duplicate rows
=XLOOKUP($G$2,$A$2:$A$11,B2:B11,"Wrong Id",0)   find an ID and return a value, with a message if not found
=XMATCH(E3,A1:A11,0)                   position of a value in a list
=SEQUENCE(10,1,A1,A1)                  create a series of numbers
```

## Business application

`XLOOKUP`, `FILTER`, `SORT` and `UNIQUE` handle the lookups, extracts and de-duplication that used to need long
formulas or manual steps. `TEXTJOIN` and `MAXIFS` are handy for reports and summaries.

## What I learned

`XLOOKUP` is easier and safer than `VLOOKUP` because it does not depend on column numbers and can show a message
when nothing is found. Dynamic array formulas spill their results into the cells below and beside them.
