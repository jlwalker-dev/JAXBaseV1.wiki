WEEK(dExpression | tExpression)


Status
Slated for Version 0.6

Remarks
Returns a numeric value indicating the week of the year.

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

? WEEK(DATE())


Return Value
Numeric

Note
WEEK() is affected by SET FDOW and SET FWEEK Command.

See Also
CDOW() Function
DAY() Function
DOW() Function
SET FDOW Command
SET FWEEK Command
