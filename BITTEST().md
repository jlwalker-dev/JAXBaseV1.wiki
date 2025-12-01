BITTEST(nExpression1, nExpression2)<br>


### Remarks
Returns a logical True (.T.) value if the specified bit is set.<br><br>

### Parameters
**nExpression1**<br>
Numeric expression to test.<br>

**nExpression2**<br>
Numeric expression of bit to test.<br><br>

### Example
>`* Demonstrate BITTEST()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`A=15`<br>
>`? BITTEST(A,0) 	&& Returns .T.`<br>
>`? BITTEST(A,1) 	&& Returns .T.`<br>
>`? BITTEST(A,2) 	&& Returns .T.`<br>
>`? BITTEST(A,3) 	&& Returns .T.`<br>
>`? BITTEST(A,4) 	&& Returns .F.`<br>


### Return Value
Numeric<br>

### Note
If either numeric expression is not an integer, it will be converted.<br>

The valid bit range for nExpression2 is 0 to 31.<br><br>

### See Also
[[BITCLEAR()]] Function<br>
[[BITLSHIFT()]] Function<br>
[[BITNOT()]] Function<br>
[[BITOR()]] Function<br>
[[BITRSHIFT()]] Function<br>
[[BITSET()]] Function<br>
[[BITTEST()]] Function<br>
[[BITXOR()]] Function<br>
