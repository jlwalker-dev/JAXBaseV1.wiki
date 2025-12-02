VAL(cExpression)<br>


### Remarks
Convert a string into a numeric expression.<br><br>

### Parameters
**cExpression**<br>
Character expression to convert into a numeric expression.<br><br>

### Example

	* Demonstrate VAL()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? VAL("1")
	? VAL("33.14")
	? VAL("ABC")


### Return Value
Numeric<br><br>

### Note
If the character expression does not contain a numeric value, 0 is returned.<br><br>

### See Also
[[SET DECIMALS]] Command<br>
[[STR()]] Function<br>
