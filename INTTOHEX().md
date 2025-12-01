INTTOHEX(nExpression)


Status
Slated for Version 0.6

Remarks
Returns the a character representation of a hexadecimal number equal to the integer portion of the nExpression parameter.

Parameters
nExpression
Numeric expression between 0 and 72,057,594,037,927,936.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? INTTOHEX(256)	&& Returns 00FF
? INTTOHEX(192038)	&& Returns 0002EE26


Return Value
Character

Note
INTTOHEX() begins to lose validity above 72,057,594,037,927,936 as scientific notation will be used at some point above that value.

INTTOHEX() returns either 4, 8, 12, or 16 characters.

See Also
BINTOC() Function
CTOBIN() Function
HEXTOINT() Function
