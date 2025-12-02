LEFT(cExpression, nExpression)<br>


### Remarks
Returns a number of characters starting at the leftmost character.<br><br>

### Parameters
**cExpression**<br>
Character expression to use to return the leftmost characters.<br>

**nExpression**
Numeric expression indicating how many characters to return.<br><br>

### Example

	* Demonstrate LEFT()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? LEFT("ABCDEFG",4)


### Return Value
Character<br>

Note
If there are fewer characters in cExpression than requested by nExpression, the entire expression is returned.  If nExpression is 0, the empty string is returned and if nExpression is negative, an error is generated.<br><br>

### See Also
[[AT()]] Command<br>
[[ATC()]] Function<br>
[[ATCLINE()]] Function<br>
[[ATLine()]] Function<br>
[[LTRIM()]] Function<br>
[[RAT()]] Function<br>
[[RATLINE()]] Function<br>
[[RIGHT()]] Function<br>
[[RTRIM()]] Function<br>
[[SUBSTR()]] Function<br>
