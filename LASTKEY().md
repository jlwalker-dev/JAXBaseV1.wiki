LASTKEY()


Status
Slated for Version 1.0

Remarks
Returns an integer expression corresponding to the last key pressed.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? "Press a key"
? INKEY(0), LASTKEY()


Return Value
Numeric

Note
The values returned by LASTKEY() are identical to the values returned by INKEY().

See Also
INKEY() Function
READKEY() Function
