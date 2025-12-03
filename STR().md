STR(nExpression [,nLength [,nDecimals]])<br>


### Remarks
Returns a character expression from a numeric with formatting options.<br><br>

### Parameters
**nExpression**<br>
Numeric expression to convert into a string.<br>

**nLength**<br>
Numeric expression indicating the length of the string.<br>

**nDecimals**<br>
Numeric expression indicating the number of decimal places.<br>

### Example

	* Demonstrate STR() 
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? STR(10,6,2)		&& Returns " 10.00"
	? STR(99998473,6,2)	&& Returns "***.**"


### Return Value
Character<br><br>

### Note
If the number will not fit into the space indicated with nLength, then an invalid number character string will appear with all asterisks.<br>

STR() will round the value displayed if the number of decimals in nExpression exceeds nDecimals.<br><br>

### See Also
[[VAL()]] Function<br>
[[STRCONV()]] Function<br>
