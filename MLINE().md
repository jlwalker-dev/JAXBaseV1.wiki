MLINE(cExpression, nLine)<br>


### Remarks
Returns the indicated line of a character expression or memo field.<br><br>

### Parameters
**cExpression**<br>
Character expression or memo field used extract the indicated line.<br>

**nLine**<br>
Numeric expression indicating which line to extract.<br><br>

### Example

	* Demonstrate MLINE()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	SET MEMOWIDTH TO 0
	lcString="Fourscore and seven years ago our fathers brought forth,"+CHR(13);
 		+"on this continent, a new nation, conceived in liberty, and"+CHR	(13);
		+"dedicated to the proposition that all men are created equal."+CHR(13);
		+"Now we are engaged in a great civil war, testing whether that"+CHR(13);
		+"nation, or any nation so conceived, and so dedicated, can "+CHR(13);
		+"long endure."

	? MLINE(2)	&& Displays line starting with "on this continent"


### Return Value
Character<br>

### Note
SET MEMOWIDTH affects how lines are calculated.  If MEMOWIDTH is set to 0 then a line terminates at a CHR(13) character.  If MEMOWIDTH is greater than 0, then lines terminate either after that many characters or at a CHR(13) character.<br><br>

### See Also
[[ALINES()]] Function<br>
[[ATLINE()]] Function<br>
[[MEMLINES()]] Function<br>
[[SET MEMOWIDTH]] Command<br>
