BITOR(nExpression1, nExpression2)


Remarks
Perform a bitwise inclusive OR operation on two values.

Parameters
nExpression1, nExpression2
Numeric expressions to perform the OR operation.

Example
* Demonstrate BITOR()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

A=15
B=164
? BITNOT(A,B) 	&& Returns 175


Return Value
Numeric

Note
If either numeric expressions are not integers, they will be converted.
The following table shows the result of a bitwise OR operation between two bits

Bit 1 | Bit 2 | OR Result
-- | -- | --
0 | 0 | 0
0 | 1 | 1
1 | 0 | 1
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
