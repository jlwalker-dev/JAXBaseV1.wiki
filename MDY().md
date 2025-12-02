MDY(dExpression | tExpression)<br>


### Remarks
Returns the date expression in month-day-year format.

### Parameters
**dExpression**<br>
Date expression to return the specified format.<br>

**tExpression**<br>
DateTime expression to return the specified format<br><br>

### Example

	* Demonstrate MDY()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	SET STRICTDATE TO 0
	ACTIVATE CONSOLE
	CLEAR
	
	? MDY({1998-05-15})	&& Displays May 05, 1998


### Return Value
Charcter<br><br>

### Note
If SET CENTURY is OFF, the year portion will be two digits, otherwise four digits will be returned.<br><br>

### See Also
[[DMY()]] Function<br>
[[SET CENTURY]] Command<br>
[[SET DATE]] Command<br>

