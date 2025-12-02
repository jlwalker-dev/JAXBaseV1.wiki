GOMONTH(dExpression | tExpression, nNumberOfMonths)<br>


### Remarks
Returns the date that is a specified number of months before or after a given Date or DateTime expression.<br><br>

### Parameters
**dExpression**<br>
Starting Date expression.<br>

**tExpression**<br>
Starting DateTime expression.<br>

**nNumberOfMonths**<br>
Numeric expression, negative or positive, indicating how many months before or after the specified Date or DateTime.<br><br>

### Example

	* Demonstrate GOMONTH()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR

	FOR I=-1 TO -10 STEP -1
		? GOMONTH(DATE(),I)
	ENDFOR


### Return Value
Date<br><br>

### Note
GOMONTH() does not support dates earlier than 1752.<br><br>

### See Also
[[CMONTH()]] Function<br>
[[DATETIME()]] Function<br>
[[GETDATE()]] Function<br>
[[GETDATETIME()]] Function<br>
[[GETTIME()]] Function<br>
