LOG10(nExpression)<br>

### Remarks
Returns the common logarithm value of the specified numeric expression.<br>

### Parameters
**nExpression**<br>
The numeric expression to which you want to get the log10 value.<br><br>

### Example

	* Demonstrate LOG10()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? LOG10(1)	&& Displays 0.00
	? LOG10(100)	&& Displays 2.00
	? LOG10(1000)	&& Displays 3.00


### Return Value
Numeric<br><br>

### Note
The base for the common logarithm is 10.<br>

The number of decimal places returned is specified by the SET DECIMALS command.<br><br>

### See Also
[[EXP()]] Function<br>
[[LOG()]] Function<br>
[[SET DECIMALS]] Command<br>
