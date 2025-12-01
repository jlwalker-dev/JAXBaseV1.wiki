FLOOR(nExpression)


Remarks
Returns the next lowest integer that is less than or equal to the specified value.

Parameters
nExpression
The numeric expression used to find the FLOOR() value.

Example
* Demonstrate FLOOR()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? FLOOR(100.3)	&& Returns 100
? FLOOR(-50.7)	&& Returns -51
? FLOOR(10)		&& Returns 10


Return Value
Numeric

See Also
CEILING()
INT()
ROUND()
