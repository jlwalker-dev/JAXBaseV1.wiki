BITOR(nExpression1, nExpression2)<br>


### Remarks
Perform a bitwise inclusive OR operation on two values.<br><br>

### Parameters
**nExpression1, nExpression2**<br>
Numeric expressions to perform the OR operation.<br><br>

### Example
>`* Demonstrate BITOR()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`A=15`<br>
>`B=164`<br>
>`? BITNOT(A,B) 	&& Returns 175`<br>


### Return Value
Numeric<br>

### Note
If either numeric expressions are not integers, they will be converted.<br>

The following table shows the result of a bitwise OR operation between two bits<br>

Bit 1 | Bit 2 | OR Result
-- | -- | --
0 | 0 | 0
0 | 1 | 1
1 | 0 | 1
1 | 1 | 1

<br>

### See Also
[[BITCLEAR()]] Function<br>
[[BITLSHIFT()]] Function<br>
[[BITNOT()]] Function<br>
[[BITOR()]] Function<br>
[[BITRSHIFT()]] Function<br>
[[BITSET()]] Function<br>
[[BITTEST()]] Function<br>
[[BITXOR()]] Function<br>
