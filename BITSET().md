BITSET(nExpression1, nExpression2)


Remarks
Sets a bit to 1 in a value.

Parameters
nExpression1
Value to alter.

nExpression2
Expression of bit to set to 1.

Example
* Demonstrate BITSET
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

A=15
B=4
? BITNOT(A,B) 	&& Returns 31


Return Value
Numeric

Note
If either numeric expression is not an integer, it will be converted.
Valid bit values for nExpression2 are 0 to 31.

See Also
BITCLEAR( ) Function
BITLSHIFT( ) Function
BITNOT( ) Function
BITOR( ) Function
BITRSHIFT( ) Function
BITSET( ) Function
BITTEST( ) Function
BITXOR( ) Function
