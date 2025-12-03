TRANSFORM(eExpression [,cFormat])<br>


### Remarks
Turns an expression into a formatted character string.<br><br>

### Parameters
**eExpression**<br>
Expression to convert (number, date, logical, etc).

**cFormat**<br>
Optional format string indicating how to format the value.<br><br>

### Example

	* Demonstrate 
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? TRANSFORM(4123.99,"99,999.99")
	? TRANSFORM(date(),"@D")


### Return Value
Character<br><br>

### Note
TRANSFORM converts expressions according as a VFP programmer would expect, while STRFORMAT converts expressions along the line of what a C# programmer would expect.<br>

If the value does not match the format string, an empty string is returned.<br><br>


### See Also
[[DTOC()]] Function<br>
[[TTOC()]] Function<br>
[[STRFORMAT()]] Function<br>
