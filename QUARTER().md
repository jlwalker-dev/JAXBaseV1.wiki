QUARTER(dExpression | tExpression [, nMonth])


Remarks
Returns the quarter of the year in which a date or datetime expression occurs.

Parameters
dExpression
Date expression to get the quarter.

tExpression
DateTime expression to get the quarter.

nMonth
Starting month for the first quarter so you can base on Fiscal Year rather than Calendar Year.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? QUARTER(DATE())


Return Value
Numeric

Note
Returns 0 if given an empty value, otherwise returns 1 – 4 indicating quarter.

See Also
CMONTH() Function
DATE() Function
DATETIME() Function
