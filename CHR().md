CHD(nExpression)


Remarks
Returns the character associated with the numeric expression.

Parameters
nExpression
Numeric expression in the range of 0 to 255.

Example
* Demonstrate CHR()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? CHR(49)	&& Displays 1
? CHR(65)	&& Displays A
? CHR(97)	&& Displays a


Return Value
Character

Note
CHR() returns a single character representing the corresponding code from the codepage table.
Prior to Version 2.0, JAXBase will use the current default codepage.

See Also
ASC() Function
INKEY() Function
SET CODEPAGE Command
