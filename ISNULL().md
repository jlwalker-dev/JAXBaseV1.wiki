ISNULL(eExpression)<br>


### Remarks
Returns a value of true (.T.) if the expression is .NULL.<br><br>

### Parameters
**eExpression**<br>
Expression to check<br><br>

### Example

	* Demonstrate  ISNULL()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	eNullValue=.NULL
	? ISNULL(eNullValue)	&& Returns .T.
	? TYPE('eNullValue')	&& Returns X
	? VARTYPE(eNullValue)	&& Returns X
	? eNullValue = null		&& Returns .NULL.


### Return Value
Logical<br><br>

### Note
Most JAXBase data types can be set to a null value.  If you set a variable holding an object to .NULL. then the object is released and the variable now holds a .NULL. value.<br>

NULL, null, .null., and .NULL. are all equivalent values in an expression.<br>

TYPE and VARTYPE return "X" for null values.<br>

### See Also
[[NVL()]] Function<br>
[[SET NULL]] Command<br>
[[TYPE()]] Function<br>
[[VARTYPE()]] Function<br>
[[Null Value Handling]]<br>
