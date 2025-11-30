BITLSHIFT(nExpression1, nExpression2)<br>


### Remarks
Moves the bits in nExpression1 left by nExpression2 positions.<br><br>

### Parameters
**nExpression1**<br>
Numeric Expression to alter.<br>

**nExpression2**<br>
Numeric expression indicating how many bits to move.<br><br>


### Example
>`* Demonstrate BITLSHIFT()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`A=255`<br>
>`B=2			&& 0 is first bit position`<br>
>`? BITLSHIFT(A,B) 	&& Returns 1020`<br>


### Return Value
Numeric<br><br>

### Note
BITLSHIFT() operations will only support a nNumericExpression2 from 0 to 31<br>

If either numeric expression is not an integer, it will be converted.<br><br>

### See Also
[[BITCLEAR()]] Function<br>
[[BITLSHIFT()]] Function<br>
[[BITNOT()]] Function<br>
[[BITOR()]] Function<br>
[[BITRSHIFT()]] Function<br>
[[BITSET()]] Function<br>
[[BITTEST()]] Function<br>
[[BITXOR()]] Function<br>
