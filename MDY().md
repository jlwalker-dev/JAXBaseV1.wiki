MDY(dExpression | tExpression)


Remarks
Returns the date expression in month-day-year format.

Parameters
dExpression
Date expression to return the specified format.

tExpression
DateTime expression to return the specified format

Example

* Demonstrate MDY()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
SET STRICTDATE TO 0
ACTIVATE CONSOLE
CLEAR

? MDY({1998-05-15})	&& Displays May 05, 1998


Return Value
Charcter

Note
If SET CENTURY is OFF, the year portion will be two digits, otherwise four digits will be returned.

See Also
DMY() Function
SET CENTURY Command
SET DATE Command

