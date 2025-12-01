LTRIM(cExpression)


Remarks
Remove the blank spaces from the left side of the expression.

Parameters
cExpression
Character expression to use in LTRIM()

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? LTRIM("    HELLO WORLD!")


Return Value
Character

Note
Very useful for removing the leading spaces from a numeric expression that was converted to a string by the STR() function.

See Also
ALLTRIM() Function
RTRIM() Function
STR() Function
TRIM() Function
