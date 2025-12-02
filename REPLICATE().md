REPLICATE(cExpression, nTimes)<br>


### Remarks
Returns a string of specified characters repeated a specified number of times.<br><br>

### Parameters
**cExpression**<br>
Character expression containing one or more characters.<br>

**nTimes**<br>
Numeric expression containing the number of times to repeat cExpression.<br><br>

### Example

	* Demonstrate REPLICATE()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? REPLICATE("+====",10)


### Return Value
Character<br><br>

### Note
The maximum length of the resulting character string is limited to available memory.<br><br>

### See Also
[[SPACE()]] Function<br>
[[CLEAR]] Commands<br>
