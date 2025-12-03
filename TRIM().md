TRIM(cExpression)<br>


### Remarks
Remove the blank spaces from the right side of the expression.  <br><br>

### Parameters
**cExpression**<br>
Character expression to use in TRIM()<br><br>

### Example

	* Demonstrate TRIM()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? LEN(TRIM("HELLO WORLD!         "))


### Return Value
Character<br>

### See Also
[[ALLTRIM()]] Function<br>
[[LTRIM()]] Function<br>
[[STR()]] Function<br>
[[RTRIM()]] Function<br>
