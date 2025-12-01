ISALPHA(cExpression [,lAll])



Remarks
Returns a logical true (.T.) if the specified character(s) are between A and Z.

Parameters
cExpression
Character expression to check.

lAll
If false (.F.) or omitted, check the first character, otherwise check all characters.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? ISALPHA("A")		&& Returns .T.
? ISALPHA("ALPHA3",.T.)	&& Returns .F.


Return Value
Logical

Note
Setting lAll to true (.T.) will force ISALPHA() to check all characters in the expression.  Each character checked must be a letter between A and Z (case insensitive).

See Also
ISBLANK()
ISDIGIT()
