INTTOHEX(nExpression)<br>



### Remarks
Returns the a character representation of a hexadecimal number equal to the integer portion of the nExpression parameter.<br><br>

### Parameters
**nExpression**<br>
Numeric expression between 0 and 72,057,594,037,927,936.<br>

### Example

	* Demonstrate 
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? INTTOHEX(256)	&& Returns 00FF
	? INTTOHEX(192038)	&& Returns 0002EE26


### Return Value
Character<br><br>

### Note
INTTOHEX() begins to lose validity above 72,057,594,037,927,936 as scientific notation will be used at some point above that value.<br>

INTTOHEX() returns either 4, 8, 12, or 16 characters.<br><br>

### See Also
[[BINTOC()]] Function<br>
[[CTOBIN()]] Function<br>
[[HEXTOINT()]] Function<br>
