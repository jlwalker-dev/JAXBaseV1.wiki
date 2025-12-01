DTOC(dExpression | tExpression)<br>


### Remarks
Returns the Date or DateTime in the regional format.<br><br>

### Parameters
**dExpression**<br>
Date expression used to return the value.<br>

**tExpression**<br>
DateTime expression used to return the value.<br>

### Example

	* Demonstrate DTOC()
	CLEAR ALL
	CLOSE ALL
	SET CENTURY ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR

	SET DATE TO AMERICAN
	? DTOC(DATE())	&& Returns date in mm-dd-yyyy format

	SET DATE TO BRITISH
	? DTOC(DATE())	&& Returns the date in dd-mm-yyyy format


### Return Value
Character<br><br>

### Note
The year will be displayed as yy if CENTURY is OFF.<br>

If a DateTime value is provided, only the date portion will be displayed.<br><br>

### See Also
[[CTOD()]] Function<br>
[[SET CENTURY]] Command<br>
[[SET DATE]] Command<br>
[[TTOC()]] Funciton<br>
