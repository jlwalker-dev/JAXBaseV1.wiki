BITXOR(nExpression1, nExpression2)


Remarks
Perform a bit-wise exclusive OR operation on two values.

Parameters
nExpression1, nExpression2
Two values with which to perform the operation.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? BITXOR(255,15) 	&& Returns 240
? BITXOR(240,15) 	&& Returns 255


Return Value
Numeric
Note
If either numeric expression is not an integer, it will be converted.
The following table shows the result of a bitwise XOR operation between two bits

Bit 1 | Bit 2 | AND Result
-- | -- | --
0 | 0 | 0
0 | 1 | 1
1 | 0 | 1
1 | 1 | 0

See Also
BITCLEAR( ) Function
BITLSHIFT( ) Function
BITNOT( ) Function
BITOR( ) Function
BITRSHIFT( ) Function
BITSET( ) Function
BITTEST( ) Function
BITXOR( ) Function
