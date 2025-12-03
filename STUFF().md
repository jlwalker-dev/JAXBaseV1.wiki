STUFF(cExpression, nStart, nLength, cReplace)<br>


### Remarks
Creates a character string by replacing a number of characters in an expression with another expression.<br><br>

### Parameters
**cExpression**<br>
Original character string that will be modified.<br>

**nStart**<br>
Numeric expression indicating which character to start the replacement.<br>

**nLength**
Numeric expression indicating how many characters in the original string will be removed, starting at the tnStart character.<br>

**cReplace**
String to insert in that location.<br><br>


### Example

	* Demonstrate STUFF()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? STUFF("abcdeghi",5,1,"f")

### Return Value
Character<br>

### Note
If nStart and nLength are greater than 0, then starting at the character indicated by nStart, that character and for a total of nLength, those characters will be removed and cReplace put in that location instead.<br>

If nStart is greater than the length of cExpression, cReplace will be appended to cExpression.<br>

If nStart is 0, then cReplace will be placed before the first character of cExpression and nStart will be ignored.<br>

If nLength is 0, then cReplace will be placed before the character indicated by nStart and inserted.  None of the cExpression characters will be removed.<br>

If nStart or nLength are negative, an error will be generated.<br><br>

### See Also
[[LEFT()]] Function<br>
[[PADC()/PADL()/PADR()]] Functions<br>
[[RIGHT()]] Function<br>
[[STREXTRACT()]] Function<br>
[[STRTRAN()]] Function<br>
[[SUBSTR()]] Function<br>
