PADC(eExpression, nResultSize [, cPadCharacter])
PADL(eExpression, nResultSize [, cPadCharacter])
PADR(eExpression, nResultSize [, cPadCharacter])


Remarks
Returns a string from an expression, padded with spaces or specified characters to the specified length, causing the eExpression to be centered, left justified, or right justified in the string.

Parameters
eExpression
Expression to convert to a string.

nResultSize
Length of the resulting string.

cPadCharacter
Character to use for padding.  If omitted, space is used.

Example
* Demonstrate PADC(), PADL(), PADR()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? PADC("HELLO",20,".")
? PADL("HELLO",20,".")
? PADR("HELLO",20,".")


Return Value
Character

Note
PADC() centers the expression, PADL() right justifies the string by putting the pad characters on the left, and PADR() left justifies the expression by putting the pad characters on the right.

See Also
ALLTRIM() Function
LEFT() Function
LTRIM() Function
RIGHT() Function
STUFF() Function
TRIM() Function 
