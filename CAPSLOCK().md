CAPSLOCK(lExpression)


Status
Slated for Version 1.0

Remarks
Returns current CAPS LOCK mode and optionally sets it.

Parameters
lExpression
Logical expression that turns CAPS LOCK on when true (.T.) and off when false (.F.).

Example
* Demonstrate CAPSLOCK()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

glOldCapsLock=CAPSLOCK()

glNewCapsLock=CAPSLOCK(!glOldCapsLock)

? glOldCapsLock, glNewCapsLock


Return Value
Logical

Note
If you do not include an argument with CAPSLOCK(), it will simply return the CAPS LOCK state.

See Also
INSMODE() Function
NUMLOCK() Function
