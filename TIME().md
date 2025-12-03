TIME([nExpression | tExpression])<br>


### Remarks
Returns the current time or converts a value to the current time.<br>

### Parameters
**nExpression**<br>
Numeric expression containing a value of seconds to convert to a Time string.<br>

**tExpression**<br>
DateTime expression which will have its Time component returned.<br><br>

### Example

	* Demonstrate TIME()
	CLEAR ALL
	CLOSE ALL
	SET HOURS TO 12
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? TIME(60)		
	? DATETIME(), TIME(DATETIME())


### ### Return Value
Character<br><br>

### Note
If the value of nExpression is less than 0 then an empty character value is returned.  If the value is greater than 86399 then the nExpression % 86400 is used to return the time.  Any digits to the right of the decimal point are rounded off to milliseconds (3 decimal places).<br>

The TIME() command is affected by the SET HOURS command.<br>

If no parameters are included, TIME() returns the current system time from the operating system.<br><br>

### See Also
[[%]] Operator<br>
[[DATETIME()]] Function<br>
[[MOD]] Command<br>
[[SET HOURS]] Command<br>
[[TOSEC()]] Function<br>
