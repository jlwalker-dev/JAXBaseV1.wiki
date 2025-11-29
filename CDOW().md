CDOW(dExpression | tExpression)


Remarks
Returns day of week from the provided Date or DateTime expression.

Parameters
dExpression
Date expression that is used to return the day of the week.

tExpression
DateTime expression that is used to return the day of the week.

Example
* Demonstrate DOW()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
SET STRICT DATE TO 0
ACTIVATE CONSOLE
CLEAR

? DOW({09/05/2025})	&& Displays Friday


Return Value
Character

Note
CDOW() returns the proper name of the day of the week in question.

See Also
DATE() Function
DATETIME( ) Function
DAY( ) Function
DOW( ) Function
SET FDOW Command
SET FWEEK Command
