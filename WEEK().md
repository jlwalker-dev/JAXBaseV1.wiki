WEEK(dExpression | tExpression)<br>

### Remarks
Returns a numeric value indicating the week of the year.<br><br>

### Parameters
**dExpression**<br>
Date expression to be used to return week number<br>

**tExpression**<br>
DateTime expression to be used to return week number<br><br>

### Example

	* Demonstrate WEEK()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? WEEK(DATE())


### Return Value
Numeric<br><br>

### Note
WEEK() is affected by SET FDOW and SET FWEEK Command.<br><br>

### See Also
[[CDOW()]] Function<br>
[[DAY()]] Function<br>
[[DOW()]] Function<br>
[[SET FDOW]] Command<br>
[[SET FWEEK]] Command<br>
