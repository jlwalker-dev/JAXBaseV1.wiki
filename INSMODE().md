INSMODE([lExpression])<br>


### Remarks
Returns the current insert mode and optionally turns the insert mode on or off.<br><br>

### Parameters
**lExpression**<br>
Logical expression used to turn the insert mode on when true (.T.) or off when false (.F).<br><br>

### Example

	* Demonstrate INSMODE()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	IF INSMODE()
		? "Insert is ON"
	ELSE
		? "Insert is OFF"
	ENDIF


### Return Value
Logical<br><br>

### See Also
[[CAPSLOCK()]] Function<br>
[[NUMLOCK()]] Function<br><br>

https://www.pinvoke.net/default.aspx/user32/GetKeyState.html
