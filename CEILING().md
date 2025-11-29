CEILING(nExpression)


Remarks
Returns the next highest integer that is greater than or equal to nExpression.

Parameters
nExpression
Numeric expression used by CEILING() to get the next highest integer.

Example
* Demonstrate CEILING()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? CEILING(10)		&& Displays 10
? CEILING(10.01)	&& Displays 11
? CEILING(-10.1)	&& Displays -10

Return Value
Numeric

Note
CEILING() rounds a number with a fractional decimal component to the next highest integer.

See Also
FLOOR( ) Function
ROUND( ) Function
Integer Field Type
