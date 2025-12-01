JUSTDRIVE(cExpression)


Status
Slated for Version 0.8

Remarks
Returns the drive or share for Windows and device for Linux from a character expression.

Parameters
cExpression
Character expression with drive-path-file information.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? JUSTDRIVE("C:\TEMP")	&& Returns "C:" in Windows


Return Value
Character

Note
If the cExpression is invalid or does not contain drive information, an empty string is returned.

See Also
JUSTEXT()
JUSTFNAME()
JUSTFULLPATH()
JUSTPATH()
JUSTSTEM()
