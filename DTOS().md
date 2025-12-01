DTOS(dExpression | tExpression)<br>


### Remarks
Returns a date as a string of numbers in year month date format.<br><br>

### Parameters
**dExpression**<br>
Date expression used to create the return value.<br><br>

**tExpression**<br>
DateTime expression used to create the return value.<br><br>

### Example

	* Demonstrate DTOS()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR

	? DTOS(DATE())	&& Returns date portion
	? DTOS(DATETIME())	&& Returns date portion


### Return Value
Character<br><br>

### Note
This function is useful for indexing Date or DateTime fields.<br>

The format of the returned string is yyyymmdd and is not affected by the SET CENTURY setting.<br><br>

### See Also
[[DATE()]] Function<br>
[[DYM()]] Function<br>
[[DATETIME()]] Function<br>
[[CTOD()]] Function<br>
[[DTOC()]] Function<br>
[[DTOT()]] Function<br>
