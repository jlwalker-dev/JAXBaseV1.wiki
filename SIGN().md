SIGN(nExpression)


Remarks
Returns -1, 0, or 1 depending on if the number is negative, zero, or positive.

Parameters
nExpression
Numeric expression to check.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? SIGN(PI())	&& Displays 1
? SIGN(-423)	&& Displays -1


Return Value
Numeric

See Also
ABS() Function
COS() Function
SIN() Function
