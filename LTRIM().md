LTRIM(cExpression)<br>


### Remarks
Remove the blank spaces from the left side of the expression.<br><br>

### Parameters
**cExpression**
Character expression to use in LTRIM()<br><br>

Example

	* Demonstrate LTRIM()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? LTRIM("    HELLO WORLD!")


### Return Value
Character<br><br>

### Note
Very useful for removing the leading spaces from a numeric expression that was converted to a string by the STR() function.<br><br>

### See Also
[[ALLTRIM()]] Function<br>
[[RTRIM()]] Function<br>
[[STR()]] Function<br>
[[RIM()]] Function<br>
