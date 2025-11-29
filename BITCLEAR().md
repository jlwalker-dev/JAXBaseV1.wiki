BITCLEAR(nExpression1, nExpression2)

Remarks
Clears the bit position nNumericExpression2 in the integer value of nNumericExpression1.

Parameters
nExpression1
Numeric expression that will have a bit cleared.

nExpression2
Numeric expression that indicates which bit is to be cleared.

Example
* Demonstrate BITCLEAR()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

A=255
B=2			&& 0 is first bit position
? BITCLEAR(A,B) 	&& Returns 251 


Return Value
Numeric
Note
BITCLEAR() operations will only support a nNumericExpression2 up to 31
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
