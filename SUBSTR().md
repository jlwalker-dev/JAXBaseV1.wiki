SUBSTR(cExpression, nStart [, nLength])<br>


### Remarks
Returns a character string by copying characters starting at nStart for nLength characters.<br><br>

### Parameters
**cExpression**<br>
Expression to extract the sub-string from.<br>

**nStart**<br>
Numeric expression containing the starting position of the character to start the copy.<br>

**nLength**
Numeric expression containing the number of characters to copy.<br><br>

### Example

	* Demonstrate SUBSTR()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? SUBSTR("LeftSide",1,4)
	? SUBSTR("Know your rights",11,5)


### Return Value
Character<br><br>

### Note
If nLength is greater than the number of characters available after nStart, then only the remaining characters will be copied.  If nStart is past the end of cExpression, an empty string will be returned; the same as if nLength is 0.<br>

If nStart or nLength are negative, an error is generated.<br><br>

### See Also
[[LEFT()]] Function<br>
[[RIGHT()]] Function<br>
[[STREXTRACT()]] Function<br>
[[STUFF()]] Function<br>
