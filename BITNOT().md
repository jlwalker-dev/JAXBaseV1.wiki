BITNOT(nExpression)


Remarks
Performs a bitwise NOT operation on the nNumbericExpression.
Parameters
nNumericExpression
Numeric expression used in the NOT operation.

Example
* Demonstrate BITNOT()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

A=15
? BITNOT(A,B) 	&& Returns -16


Return Value
Numeric
Note
If nNumericExpression is not an integer value, it will be converted.
See Also
BITCLEAR( ) Function
BITLSHIFT( ) Function
BITNOT( ) Function
BITOR( ) Function
BITRSHIFT( ) Function
BITSET( ) Function
BITTEST( ) Function
BITXOR( ) Function
