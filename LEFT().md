LEFT(cExpression, nExpression)


Remarks
Returns a number of characters starting at the leftmost character.

Parameters
cExpression
Character expression to use to return the leftmost characters.

nExpression
Numeric expression indicating how many characters to return.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? LEFT("ABCDEFG",4)


Return Value
Character

Note
If there are fewer characters in cExpression than requested by nExpression, the entire expression is returned.  If nExpression is 0, the empty string is returned and if nExpression is negative, an error is generated.

See Also
AT()
ATC() Function
ATCLINE() Function
ATLine() Function
LTRIM() Function
RAT() Function
RATLINE() Function
RIGHT() Function
RTRIM() Function
SUBSTR() Function
