LOG(nExpression)<br>


### Remarks
Returns the natural logarithm of the specified numeric expression.<br><br>

### Parameters
**nExpression**<br>
The numeric expression to which you want to get the logarithmic value.<br><br>

### Example

	* Demonstrate LOG()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? LOG(1)	&& Displays 0.00
	? LOG(100)	&& Displays 4.61
	? LOG(1000)	&& Displays 6.91


### Return Value
Numeric<br><br>

### Note
The base for the natural logarithm is the constant **_e_**.<br>

The number of decimal places returned is specified by the SET DECIMALS command.<br>

### See Also
[[EXP()]] Function<br>
[[LOG10()]] Function<br>
[[SET DECIMALS]] Command<br>
