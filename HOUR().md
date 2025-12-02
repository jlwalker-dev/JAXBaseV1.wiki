HOUR(dExpression | tExpression)<br>


### Remarks
Returns the hour from a DateTime expression.<br><br>

### Parameters
**dExpression**<br>
Expression holding a Date value.<br>

**tExpression**<br>
Expression holding a DateTime value.<br><br>

### Example

	* Demonstrate HOUR()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? HOUR(DATETIME())


### Return Value
Numeric### 

### Note
If dExpression is provided, HOUR() always returns 0.<br>

The return value is always based on the 24-hour clock.<br><br>

### See Also
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[GETDATE()]] Function<br>
[[GETTIME()]] Function<br>
[[TIME()]] Function<br>
