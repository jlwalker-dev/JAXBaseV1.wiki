INSMODE([lExpression])


Status
Slated for Version 1.0

Remarks
Returns the current insert mode and optionally turns the insert mode on or off.

Parameters
lExpression
Logical expression used to turn the insert mode on when true (.T.) or off when false (.F).

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

IF INSMODE()
	? "Insert is ON"
ELSE
	? "Insert is OFF"
ENDIF


Return Value
Logical

See Also
CAPSLOCK() Function
NUMLOCK() Function

(https://www.pinvoke.net/default.aspx/user32/GetKeyState.html)
