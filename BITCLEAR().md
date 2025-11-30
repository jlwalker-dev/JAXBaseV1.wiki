BITCLEAR(nExpression1, nExpression2)<br>

### Remarks
Clears the bit position nNumericExpression2 in the integer value of nNumericExpression1.<br><br>

### Parameters
**nExpression1**<br>
Numeric expression that will have a bit cleared.<br>

**nExpression2**<br>
Numeric expression that indicates which bit is to be cleared.<br><br>

### Example
>`* Demonstrate BITCLEAR()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`A=255`<br>
>`B=2			&& 0 is first bit position`<br>
>`? BITCLEAR(A,B) 	&& Returns 251 `<br>


### Return Value
Numeric<br><br>

### Note
BITCLEAR() operations will only support a nNumericExpression2 from 0 to 31<br>

If either numeric expression is not an integer, it will be converted.<br>

### See Also
[[BITCLEAR()]] Function<br>
[[BITLSHIFT()]] Function<br>
[[BITNOT()]] Function<br>
[[BITOR()]] Function<br>
[[BITRSHIFT()]] Function<br>
[[BITSET()]] Function<br>
[[BITTEST()]] Function<br>
[[BITXOR()]] Function<br>
