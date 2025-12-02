SUBSTR(cExpression, nStart [, nLength])


Remarks
Returns a character string by copying characters starting at nStart for nLength characters.

Parameters
cExpression
Expression to extract the sub-string from.

nStart
Numeric expression containing the starting position of the character to start the copy.

nLength
Numeric expression containing the number of characters to copy.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? SUBSTR("LeftSide",1,4)
? SUBSTR("Know your rights",11,5)


Return Value
Character

Note
If nLength is greater than the number of characters available after nStart, then only the remaining characters will be copied.  If nStart is past the end of cExpression, an empty string will be returned; the same as if nLength is 0.

If nStart or nLength are negative, an error is generated.

See Also
LEFT() Function
RIGHT() Function
STREXTRACT() Function
STUFF() Function
