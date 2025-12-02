PI([nDecimals])<br>


### Remarks
Returns the value of PI<br><br>

### Parameters
**nDecimals**<br>
Numeric expression 0 to 15 indicating how many decimal places to express.<br><br>

### Example

	* Demonstrate PI()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? PI()
	? PI(4)
	? PI(10)


### Return Value
Numeric<br><br>

### Note
The number of decimals shown using PI() is limited by the SET DECIMALS value. Using the nDecimals parameter, you can override the SET DECIMALS setting.<br><br>

### See Also
[[SET DECIMALS]] Command<br>
