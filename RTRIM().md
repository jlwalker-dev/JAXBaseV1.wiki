RTRIM(cExpression, [cExpr2 [, cExpr3...]])<br>


### Remarks
Remove the blank spaces from the right side of the expression.<br><br>

### Parameters
**cExpression**<br>
Character expression to use in RTRIM()<br>

**cExpr2 [, cExpr3…]**<br>
List of characters or strings to remove from the end of the string.<br><br>

### Example

	* Demonstrate RTRIM()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? LEN(RTRIM("HELLO WORLD!         "))


### Return Value
Character<br><br>

### See Also
[[ALLTRIM()]] Function<br>
[[LTRIM()]] Function<br>
[[STR()]] Function<br>
[[TRIM()]] Function<br>
