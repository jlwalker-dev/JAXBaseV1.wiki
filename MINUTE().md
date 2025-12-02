MINUTE(tExpression | dExpression)<br>


### Remarks
Returns the minute portion of the specified DateTime value.<br><br>

### Parameters
**tExpression**<br>
DateTime value to get the MINUTE() value<br>

**dExpression**<br>
Date value to get the MINUTE() value<br><br>

### Example 

	* Demonstrate MINUTE()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? MINUTE(DATETIME())


### Return Value
Numeric<br><br>

### Note
The minute result of a Date value is always 0.<br><br>

### See Also
[[CTOT()]] Function<br>
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[DTOT()]] Function<br>
[[HOUR()]] Function<br>
[[SEC()]] Function<br>
[[SET SECONDS]] Command<br>
[[TIME()]] Function<br>
