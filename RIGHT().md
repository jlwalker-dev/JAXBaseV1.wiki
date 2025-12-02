RIGHT(cExpression, nExpression)


Remarks
Returns the specified number of rightmost characters.

Parameters
cExpression
Character expression containing string which you want the rightmost characters.

nExpression
Numeric expression indicating how many characters to return.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? RIGHT("HELLO WORLD!",6)	&& Returns WORLD!


Return Value
Character

Note
If nExpression is 0, an empty string is returned.  If nExpression is greater than the number of characters in the string, the whole string is returned.

See Also
AT() Fuction
ATLINE() Function
LEFT() Function
LTRIM() Function
RTRIM() Function
SUBSTR() Function
TRIM() Function
