ISDIGIT(cExpression [,cIgnore])<br>



### Remarks
Returns a logical true (.T.) if the specified character string are all digits (0 – 9).<br><br>

### Parameters
**cExpression**<br>
Character expression to check.<br>

**cIgnore**<br>
Character expression with characters to ignore (default is empty string).<br><br>

### Example

	* Demonstrate ISDIGIT()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? ISALPHA("1234")				&& Returns .T.
	? ISALPHA("-1234.17",".")			&& Returns .F.
	? ISALPHA("123-00-9876","-")		&& Returns .T.
	? ISALPHA("(809) 555-1230","() -")	&& Returns .T.


### Return Value
Logical<br><br>

### Note
Any characters found in the cIgnore expression (case sensitive) will be ignored.  Each character checked must be a digit between 0 and 9.<br>

ISDIGIT() will is not sufficient to check if the string can be converted to a numeric expression unless cIgnore is empty or omitted.<br><br>

### See Also
[[ISBLANK()]] Function<br>
[[ISDIGIT()]] Function<br>
