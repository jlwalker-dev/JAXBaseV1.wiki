CMONTH(dExpression | tExpression)


Remarks
Returns the name of the month for the specified date.

Parameters
dExpression
Date expression used to return the name of the month.

tExpression
DateTime expression used to return the name of the month.



Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET STRICTDATE TO 0
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? CMONTH({01/01/2025})	&& Displays January
? CMONTH({07/01/2025})	&& Displays July


Return Value
Chracter

Note
CMONTH() returns the name of the month as a string in proper noun format.

See Also
DATE() Function
DATETIME( ) Function
DMY( ) Function
MDY( ) Function
MONTH( ) Function
