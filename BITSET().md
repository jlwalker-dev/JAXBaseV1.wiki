BITSET(nExpression1, nExpression2)<br>


### Remarks
Sets a bit to 1 in a value.<br>

### Parameters
**nExpression1**<br>
Value to alter.<br>

**nExpression2**<br>
Expression of bit to set to 1.<br><br>

### Example
>`* Demonstrate BITSET`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`A=15`<br>
>`B=4`<br>
>`? BITNOT(A,B) 	&& Returns 31`<br>


### Return Value
Numeric<br>

### Note
If either numeric expression is not an integer, it will be converted.<br>

Valid bit values for nExpression2 are 0 to 31.<br>

### See Also
[[BITCLEAR()]] Function<br>
[[BITLSHIFT()]] Function<br>
[[BITNOT()]] Function<br>
[[BITOR()]] Function<br>
[[BITRSHIFT()]] Function<br>
[[BITSET()]] Function<br>
[[BITTEST()]] Function<br>
[[BITXOR()]] Function<br>
