QUARTER(dExpression | tExpression [, nMonth])<br>


### Remarks
Returns the quarter of the year in which a date or datetime expression occurs.<br><br>

### Parameters
**dExpression**<br>
Date expression to get the quarter.<br>

**tExpression**<br>
DateTime expression to get the quarter.<br>

**nMonth**<br>
Starting month for the first quarter so you can base on Fiscal Year rather than Calendar Year.<br><br>

### Example

	* Demonstrate QUARTER()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? QUARTER(DATE())


### Return Value
Numeric<br><br>

### Note
Returns 0 if given an empty value, otherwise returns 1 – 4 indicating quarter.<br><br>

### See Also
[[CMONTH()]] Function<br>
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
