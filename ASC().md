ASC(cExpression)


Remarks
Returns the ASCII value of the first character of the character expression.

Parameters
cExpression
A character expression.

Example
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE

lcStr="FOUR SCORE"

FOR I=1 TO LEN(lcStr)
	? ASC(SUBSTR(lcStr,I,1))
ENDFOR

Note
ASC() will only return the ASCII value of the first character if given more than one.

See Also
CHR( ) Function
SUBSTR() Function
JAXBase Character Functions

