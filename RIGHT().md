RIGHT(cExpression, nExpression)<br>


### Remarks
Returns the specified number of rightmost characters.<br><br>

### Parameters
**cExpression**<br>
Character expression containing string which you want the rightmost characters.<br>

**nExpression**<br>
Numeric expression indicating how many characters to return.<br><br>

### Example

	* Demonstrate RIGHT()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? RIGHT("HELLO WORLD!",6)	&& Returns WORLD!


### Return Value
Character<br><br>

### Note
If nExpression is 0, an empty string is returned.  If nExpression is greater than the number of characters in the string, the whole string is returned.<br><br>

### See Also
[[AT()]] Fuction<br>
[[ATLINE()]] Function<br>
[[LEFT()]] Function<br>
[[LTRIM()]] Function<br>
[[RTRIM()]] Function<br>
[[SUBSTR()]] Function<br>
[[TRIM()]] Function<br>
