SQRT(nExpression)


Remarks
Returns the square root of a number.

Parameters
nExpression
Numeric value from which to get the square root.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? SQRT(4)	&& Returns 2
? SQRT(144)	&& Returns 12
? SQRT(42)	&& Returns "The Answer to Life, the Universe, and Everything" (kidding) 6.48


Return Value
Numeric

Note
The number of decimal places returned is subject to SET DECIMALS.

See Also
COS() Function
INT() Function
SIN() Function
TAN() Function
SET DECIMALS Command
