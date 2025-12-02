MIN(eExpression1, eExpression2, eExpression3 ...)<br>

### Remarks
MAX returns the maximum value from a list of values of the same type.  <br><br>

### Parameters
**eExpression1, eExpression2, eExpression3 …**<br>
List of same data type values to compare.<br><br>

### Example

	* Demonstrate MAX()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? MIN(1,2,3) 			&& Returns 1
	? MIN(-4,1,1.5,0.24,2) 	^& Returns -4
	? MIN("A","D4","p","Z")	&& Returns "A"

### Return Value
Value of same data type as those compared<br><br>

### See Also
[[CALCULATE]] Command<br>
[[MAX()]] Function<br>
