RTOD(nExpression)


Remarks
Changes radians to degrees.

Parameters
nExpression
Numeric expression containing radians value.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? RTOD(ACOS(0))	&& Displays 90.00
? RTOD(0.7854)	&& Displays 45.00		


Return Value
Numeric

Note
Often times used in conjunction with COS(), TAN(), ACOS(), etc.

See Also
COS() Function
DTOR() Function
SIN() Function
TAN() Function
