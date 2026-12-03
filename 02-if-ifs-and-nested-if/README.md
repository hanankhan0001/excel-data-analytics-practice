# 02 - IF, IFS and Nested IF

**Course lessons:** 4 (IF formulas), 5 (Nested IF and IFS), and the IF sheets in Lesson 13

These lessons were about making a sheet decide something: pass or fail, yes or no, which grade, which discount.

## Formulas used (copied from the workbooks)

**IF with AND / OR** (does a student pass every subject? is an employee promoted?)

```
=IF(AND(C2>=35,D2>=35,E2>=35),"Pass","Fail")
=IF(OR(C2<35,D2<35,E2<35),"Fail","Pass")
=IF(AND(C2>=130,D2>=5),"YES","NO")
```

`AND` needs every condition to be true. `OR` needs only one.

**Nested IF** (one formula, several outcomes)

```
=IF(G2>=90,"A++",IF(G2>=75,"A+",IF(G2>=60,"A",IF(G2>=45,"B",IF(G2>=35,"C","FAIL")))))
=IF(C2="MANAGER",5000,IF(C2="SUPERVISOR",3000,IF(C2="CLERK",2500,2000)))
```

**IFS** (the same idea without the extra brackets)

```
=IFS(C2>=150,40%,C2>=120,30%,C2>=99,20%,C2<=98,0%)
=IFS(E2=5,"Very Good",E2=4,"Good",E2=3,"Do Better",E2=2,"Bad",E2=1,"Poor")
```

## Screenshots

**IFS: discount by quantity ordered, and a rating label** (source: my practice workbook)

![IFS discount and rating](images/book1-ifs-discount-and-rating-mine.png)

**Nested IF: bonus by designation** (source: my practice workbook)

![Nested IF bonus](images/lesson13-nested-if-bonus-mine.png)

**IF with AND / OR on salary and designation** (source: my practice workbook)

![IF AND OR](images/lesson13-if-and-or-mine.png)

**Pass/fail with AND and OR** (source: course workbook)

![IF AND OR pass fail](images/lesson4-if-and-or-course.png)

**Promotion check with AND and OR** (source: course workbook)

![Promotion check](images/lesson4-promotion-and-or-course.png)

**Nested IF grades** (source: course workbook)

![Nested IF grades](images/lesson5-nested-if-grades-course.png)

## Business application

- HR: bonus or promotion rules by designation, days worked or rating.
- Sales: tiered discounts by order size (my discount example gives 40% from 150 units, 30% from 120, 20% from 99).
- Reporting: turning numbers into labels (Best, Good, Average) that are easier to read.

## What I learned

The order of conditions matters in a nested IF or in IFS: Excel stops at the first one that is true, so I check
the highest threshold first. IFS is easier to read than a long nested IF.
