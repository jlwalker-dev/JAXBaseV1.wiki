NUMLOCK([lExpression])


Status
Slated for Version 1.0

Remarks
Returns the current state of the Num Lock key and optionally sets the state.

Parameters
lExpression
Logical expression that, if it is present, will set the state of the Num Lock key.

Example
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


Return Value
Logical

See Also
CAPSLOCK() Function
INSMODE() Function
