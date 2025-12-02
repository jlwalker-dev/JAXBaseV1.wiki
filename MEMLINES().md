MEMLINES(cExpression)<br>


### Remarks
Returns the number of lines in a character expression or memo field.<br><br>

### Parameters
**cExpression**<br>
A character expression or memo field name.<br><br>

### Example

	* Demonstrate MEMLINES()
	CLEAR ALL
	CLOSE ALL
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

	? MEMLINES(lcString)	&& Returns 6

	SET MEMOWIDTH TO 40
	? MEMLINES(lcString)	&& Returns 11


### Return Value
Numeric<br><br>

### Note
SET MEMOWIDTH affects how lines in a large string or memo field are counted.  If MEMOWIDTH is 0 then a CHR(13) is considered the end of a line.  If MEMOWIDTH is set to a positive number, then if the number of characters in a line reach that value, the line is broken there and or at a CHR(13) character.<br><br>

### See Also
[[ALINES()]] Function<br>
[[ATLINE()]] Function<br>
[[COPY MEMO]] Command<br>
[[MLINE()]] Function<br>
[[MODIFY MEMO]] Command<br>
[[SCATTER]] Command<br>
[[SET MEMOWIDTH]] Command<br>
