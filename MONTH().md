MONTH(dExpression | tExpression)


Status
Slated for Version 0.6

Remarks
Returns the month number from a Date or DateTime expression.

Parameters
dExpression
Date expression used to extract the month.

tExpression
DateTime expression used to extract the month.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
SET STRICTDATE TO 0
SET DATE TO AMERICAN
ACTIVATE CONSOLE
CLEAR

? MONTH({12/14/2025)}
? MONTH({2023/7/1})


Return Value
Numeric

Note
MONTH() returns a number between 1 and 12 with January is month 1 and December is the 12th month.

See Also
CMONTH() Function
DAY() Function
QUARTER() Function
YEAR() Function
