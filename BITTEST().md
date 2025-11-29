BITTEST(nExpression1, nExpression2)


Remarks
Returns a logical True (.T.) value if the specified bit is set.

Parameters
nExpression1
Numeric expression to test.

nExpression2
Numeric expression of bit to test.

Example
* Demonstrate BITTEST()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

A=15
? BITTEST(A,0) 	&& Returns .T.
? BITTEST(A,1) 	&& Returns .T.
? BITTEST(A,2) 	&& Returns .T.
? BITTEST(A,3) 	&& Returns .T.
? BITTEST(A,4) 	&& Returns .F.


Return Value
Numeric

Note
If either numeric expression is not an integer, it will be converted.
The valid bit range for nExpression2 is 0 to 31.

See Also
BITCLEAR( ) Function
BITLSHIFT( ) Function
BITNOT( ) Function
BITOR( ) Function
BITRSHIFT( ) Function
BITSET( ) Function
BITTEST( ) Function
BITXOR( ) Function
