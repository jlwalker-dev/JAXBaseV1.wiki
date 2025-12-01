DYM(dExpression | tExpression)<br>


### Remarks
Returns a date in the dd-Month-year format.<br><br>

### Parameters
**dExpression**<br>
Date expression to convert.<br>

**tExpression**<br>
DateTime expression to convert.<br><br>

### Example

	* Demonstrate 
	CLEAR ALL
	CLOSE ALL
	SET CENTURY ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR

	? DYM(DATETIME())	&& Returns current date in dd-Month-yyyy formate
	? DYM({09/06/2025})	&& Returns 06-September-2025


### Return Value
Character<br><br>

### Note
Returns the date portion of the expression in the dd-Month-yyyy format if CENTURY is set on.<br>

Returns the date portion of the expression in the dd-Month-yy format if CENTURY is set OFF.<br>

Returns an empty character value if an error occurs.<br>

The month name is not abbreviated.<br>


### See Also
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[MDY()]] Function<br>
[[SET CENTURY]] Command<br>
[[SET DATE]] Command<br>
