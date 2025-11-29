ASIN(nExpression)


Remarks
Returns in radians the arc sine of a numeric expression.

Parameters
nExpression
A numeric expression ranging from +1 to -1.



Example

* Demonstrate ASCAN()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE





Return Value
Numeric

Note
If the array name does not exist, it will be created.  If the array name already exists, it will be overwritten and the corresponding number of rows created, or 0 if none were created.  If no rows are created, the array will not be created, and if the array name already exists, it will not be changed.

The value ASIN( ) returns can range from –pi/2 through +pi/2 ( –1.57079 to 1.57079). 

The number of decimal places in the display of the result can be specified with SET DECIMALS.

Use RTOD() to convert radians to degrees.

See Also
RTOD( ) Function
SET DECIMALS Command
SIN( ) Function
