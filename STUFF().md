STUFF(cExpression, nStart, nLength, cReplace)


Status
Slated for Version 0.6

Remarks
Creates a character string by replacing a number of characters in an expression with another expression.

Parameters
cExpression
Original character string that will be modified.

nStart
Numeric expression indicating which character to start the replacement.

nLength
Numeric expression indicating how many characters in the original string will be removed starting at the tnStart character.

cReplace
String to insert in that location.


Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR







Return Value
Character

Note
If nStart and nLength are greater than 0, then starting at the character indicated by nStart, that character and for a total of nLength, those characters will be removed and cReplace put in that location instead.

If nStart is greater than the length of cExpression, cReplace will be appended to cExpression.

If nStart is 0, then cReplace will be placed before the first character of cExpression and nStart will be ignored.

If nLength is 0, then cReplace will be placed before the character indicated by nStart and inserted.  None of the cExpression characters will be removed.

If nStart or nLength are negative, an error will be generated.

See Also
LEFT() Function
PADC() | PADL() | PADR() Functions
RIGHT() Function
STREXTRACT() Function
STRTRAN() Function
SUBSTR() Function
