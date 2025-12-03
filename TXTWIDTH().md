TXTWIDTH(cExpression, cFont, nSize [, cStyle]])<br>



### Remarks
Returns the width of a string in pixels based on the current or specified font information.<br><br>

### Parameters
**cExpression**<br>
Expression containing the character string to measure.<br>

**cFont**<br>
Required character expression holding the name of the font to use.  The font name will match the first available font in a case-insensitive search.  In Windows, "COURIER" will usually match "Courier New" while in Linux it will usually match "Courier".<br>

**nSize**<br>
Required numeric expression indicating font size.<br>

**cStyle**<br>
Optional character expression indicating font styles. Omitted or empty string means normal style.<br>

Character | Font   Style
-- | --
B | Bold
I | Italic
O | Outline
Q | Opaque
S | Shadow
- | Strikeout
T | Transparent
U | Underline

<br>

### Example

	* Demonstrate TXTWIDTH()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? TXTWIDTH("hello!", "Courier", 10)



### Return Value
Numeric<br>

### Note
If the font and size combination is not available, TXTWIDTH will return 0.<br><br>


### See Also
[[GETFONT()]] Function<br>
[[LEN()]] Function<br>
