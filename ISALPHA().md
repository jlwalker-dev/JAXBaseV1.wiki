ISALPHA(cExpression [,lAll])<br>



### Remarks
Returns a logical true (.T.) if the specified character(s) are between A and Z.<br><br>

### Parameters
**cExpression**<br>
Character expression to check.<br>

**lAll**<br>
If false (.F.) or omitted, check the first character, otherwise check all characters.<br><br>

### Example

	* Demonstrate 
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? ISALPHA("A")		&& Returns .T.
	? ISALPHA("ALPHA3",.T.)	&& Returns .F.


### Return Value
Logical<br><br>

### Note
Setting lAll to true (.T.) will force ISALPHA() to check all characters in the expression.  Each character checked must be a letter between A and Z (case-insensitive).<br><br>

### See Also
[[ISBLANK()]] Function<br>
[[ISDIGIT()]] Function<br>
