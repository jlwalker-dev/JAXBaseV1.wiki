WITH oVar
	Command block
ENDWITH


Status
Slated for Version 1
Remarks
Specifies what object to use with properties in a block of code.

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

WITH _MOUSE
	? .XPos
	? .YPos
ENDIWTH


Note
WITH allows you a short-cut to working with an object by assuming that any .cName is a property that belongs to that object.  If the .cName literal expression is not a property of the object in the WITH command, an error is generated.


See Also
ADD CLASS Command
CREATE CLASS Command
CREATEOBJECT() Command
