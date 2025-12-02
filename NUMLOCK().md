NUMLOCK([lExpression])<br>


### Remarks
Returns the current state of the Num Lock key and optionally sets the state.<br><br>

### Parameters
**lExpression**<br>
Logical expression that, if it is present, will set the state of the Num Lock key.<br><br>

### Example

	* Demonstrate NUMLOCK()
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	IF NUMLOCK()
		? "NUMLOCK is set on"
	ELSE
		? "NUMLOCK is set off"
	ENDIF


### Return Value
Logical<br><br>

### See Also
[[CAPSLOCK()]] Function<br>
[[INSMODE()]] Function<br>
