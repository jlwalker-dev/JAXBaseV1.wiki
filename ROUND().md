ROUND(nExpression, nDecimals)


Remarks
Rounds a numeric expression to a specified number of decimal places.

Parameters
nExpression
Numeric expression to round.

nDecimals
Numeric expression indicating number of decimal places to round nExpression.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

SET DECIMALS TO 4
SET FIXED ON

? ROUND(123.4567,3) && Displays 123.4570
? ROUND(123.4567,2) && Displays 123.4600
? ROUND(123.4567,0) && Displays 123.0000


Return Value
Numeric

See Also
CEILING() Function
FLOOR() Function
INT() Function
SET DECIMALS Command
SET FIXED Command
