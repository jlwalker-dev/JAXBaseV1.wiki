YEAR(dExpression | tExpression)<br>


### Remarks
Returns the year portion of a Date or DateTime expression.<br><br>

### Parameters
**dExpression**<br>
Date expression to be used to return week number<br>

**tExpression**<br>
DateTime expression to be used to return week number<br><br>

### Example

	* Demonstrate YEAR()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? YEAR(DATE())


### Return Value
Numeric<br><br>

### Note
YEAR() returns the full year (1 – 9999) and is not affected by the SET CENTURY Command.<br><br>

### See Also
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[SET CENTURY]] Command<br>
