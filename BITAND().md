BITAND(nExpression1, nExpression2)

Remarks
Performs a bitwise AND operation on two integer values and returns the result.

Parameters
nExpression1, nExpression2
Integer values used in the BITAND expression.

Example
* Demonstrate BITAND()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

A=43		&& 00101011
C=226		&& 11100010

? BITAND(A,C)	&& Returns 34


Return Value
Numeric
Note
If either numeric expression is not an integer, it will be converted.
The following table shows the result of a bitwise AND operation between two bits


Bit 1 | Bit 2 | AND Result
-- | -- | --
0 | 0 | 0
0 | 1 | 0
1 | 0 | 0
1 | 1 | 1

See Also
BITCLEAR( ) Function
BITLSHIFT( ) Function
BITNOT( ) Function
BITOR( ) Function
BITRSHIFT( ) Function
BITSET( ) Function
BITTEST( ) Function
BITXOR( ) Function
