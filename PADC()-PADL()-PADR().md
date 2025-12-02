PADC(eExpression, nResultSize [, cPadCharacter])<br>
PADL(eExpression, nResultSize [, cPadCharacter])<br>
PADR(eExpression, nResultSize [, cPadCharacter])<br>


### Remarks
Returns a string from an expression, padded with spaces or specified characters to the specified length, causing the eExpression to be centered, left justified, or right justified in the string.<br><br>

### Parameters
**eExpression**<br>
Expression to convert to a string.<br>

**nResultSize**<br>
Length of the resulting string.<br>

**cPadCharacter**
Character to use for padding.  If omitted, space is used.<br><br>

Example
	* Demonstrate PADC(), PADL(), PADR()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR

	? PADC("HELLO",20,".")
	? PADL("HELLO",20,".")
	? PADR("HELLO",20,".")

### Return Value
Character<br><br>

### Note
PADC() centers the expression, PADL() right justifies the string by putting the pad characters on the left, and PADR() left justifies the expression by putting the pad characters on the right.<br><br>

### See Also
[[ALLTRIM()]] Function<br>
[[LEFT()]] Function<br>
[[LTRIM()]] Function<br>
[[RIGHT()]] Function<br>
[[STUFF()]] Function<br>
[[TRIM()]] Function <br>
