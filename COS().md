COS(nExpression)


Remarks
Returns the cosine of a numeric expression.

Parameters
nExpression
Numeric expression used by the COS() function.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? COS(0)	&& Displays 1.00
? COS(PI())	&& Displays -1.00
? COS(45)	&& Displays 0.53
? COS(1024)	&& Displays 0.99


Return Value
Numeric

Note
COS() returns readians.  Use DTOR() to convert an angle from degrees to radians and RTOD() to convert radians to degrees.

The number of decimal places returned is dictated by SET DECIMALS.  The value COS() returns is between -1 and +1 inclusive.

See Also
ACOS( ) Function
DTOR( ) Function
RTOD( ) Function
SET DECIMALS Command
SIN( ) Function
TAN() Function
