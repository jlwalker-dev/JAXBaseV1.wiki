YEAR(dExpression | tExpression)


Remarks
Returns the year portion of a Date or DateTime expression.

Parameters
dExpression
Date expression to be used to return week number

tExpression
DateTime expression to be used to return week number

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? YEAR(DATE())


Return Value
Numeric

Note
YEAR() returns the full year (1 – 9999) and is not affected by the SET CENTURY Command.

See Also
DATE() Function
DATETIME() Function
SET CENTURY Command
