RTOD(nExpression)<br>


### Remarks
Changes radians to degrees.<br><br>

### Parameters
**nExpression**<br>
Numeric expression containing radians value.<br><br>

Example

	* Demonstrate RTOD()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? RTOD(ACOS(0))	&& Displays 90.00
	? RTOD(0.7854)	&& Displays 45.00		


### Return Value
Numeric<br><br>

### Note
Often times used in conjunction with COS(), TAN(), ACOS(), etc.<br>

### See Also
[[COS()]] Function<br>
[[DTOR()]] Function<br>
[[SIN()]] Function<br>
[[TAN()]] Function<br>
