BITAND(nExpression1, nExpression2)<br>

### Remarks
Performs a bitwise AND operation on two integer values and returns the result.<br>

### Parameters
**nExpression1, nExpression2**<br>
Integer values used in the BITAND expression.<br>

### Example
>`* Demonstrate BITAND()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`A=43		&& 00101011`<br>
>`C=226		&& 11100010`<br>
>
>`? BITAND(A,C)	&& Returns 34`<br>


### Return Value
Numeric<br><br>


### Note
If either numeric expression is not an integer, it will be converted.<br>

The following table shows the result of a bitwise AND operation between two bits<br>


Bit 1 | Bit 2 | AND Result
-- | -- | --
0 | 0 | 0
0 | 1 | 0
1 | 0 | 0
1 | 1 | 1

### See Also
[[BITCLEAR()]] Function<br>
[[BITLSHIFT()]] Function<br>
[[BITNOT()]] Function<br>
[[BITOR()]] Function<br>
[[BITRSHIFT()]] Function<br>
[[BITSET()]] Function<br>
[[BITTEST()]] Function<br>
[[BITXOR()]] Function<br>
