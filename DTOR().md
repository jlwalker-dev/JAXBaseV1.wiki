DTOR(nExpression)


Remarks
Transforms degrees to radians.

Parameters
nExpression
Numeric expression specifying degrees.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? DTOR(40)	&& Returns 0.70
? DTOR(400)	&& Returns 6.98


Return Value
Numeric

Note
The number of decimal points returned is determined by the SET DECIMALS command.

Use RTOD() to turn radians to degrees.

See Also
ACOS() Function
ASIN() Function
ATAN() Function
ATN2() Function
COS() Function
RTOD() Function
SIN() Function
TAN() Function
