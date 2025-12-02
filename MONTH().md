MONTH(dExpression | tExpression)<br>


### Remarks
Returns the month number from a Date or DateTime expression.<br><br>

### Parameters
**dExpression**<br>
Date expression used to extract the month.<br>

**tExpression**<br>
DateTime expression used to extract the month.<br><br>

### Example

	* Demonstrate MONTH()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	SET STRICTDATE TO 0
	SET DATE TO AMERICAN
	ACTIVATE CONSOLE
	CLEAR
	
	? MONTH({12/14/2025)}
	? MONTH({2023/7/1})


### Return Value
Numeric<br><br>

### Note
MONTH() returns a number between 1 and 12 with January is month 1 and December is the 12th month.<br><br>

### See Also
[[CMONTH()]] Function<br>
[[DAY()]] Function<br>
[[QUARTER()]] Function<br>
[[YEAR()]] Function<br>
