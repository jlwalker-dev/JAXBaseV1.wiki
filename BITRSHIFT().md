BITRSHIFT(nExpression1, nExpression2)

Remarks
Moves the bits in nExpression1 right by nExpression2 positions.

Parameters
nExpression1
Numeric Expression to alter.

nExpression2
Numeric expression indicating how many bits to move.


Example
* Demonstrate BITLSHIFT()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

A=255
B=2			&& 0 is first bit position
? BITRSHIFT(A,B) 	&& Returns 63


Return Value
Numeric

Note
BITRSHIFT() operations will only support a nNumericExpression2 up to 31
If either numeric expression is not an integer, it will be converted.

See Also
BITCLEAR( ) Function
BITLSHIFT( ) Function
BITNOT( ) Function
BITOR( ) Function
BITRSHIFT( ) Function
BITSET( ) Function
BITTEST( ) Function
BITXOR( ) Function
