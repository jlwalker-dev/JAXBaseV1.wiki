ACOS(nExpression)


Remarks
Returns the arc cosine of the numeric expression.

Parameters
nExpression
The numeric expression to use whose arc cosign is returned.  The value of nExpression can start at -1 and go as high as +1.  The value returned ranges from zero to PI (3.14159265)

Example
? ACOS(.5)		&& Returns 1.05
? RTOD(ACOS(.5))	&& Returns 60


Return Value
Numeric

Note
If the nExpression is out of range, an error will be generated.

See Also
ASIN( ) Function
ATAN( ) Function
ATN2( ) Function
ACOS( ) Function
DTOR( ) Function
RTOD( ) Function
SIN( ) Function
TAN( ) Function
SET DECIMALS Command
