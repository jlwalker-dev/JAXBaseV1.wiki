TRIM(cExpression)


Remarks
Remove the blank spaces from the right side of the expression.  

Parameters
cExpression
Character expression to use in TRIM()

Example
* Demonstrate TRIM()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? LEN(TRIM("HELLO WORLD!         "))


Return Value
Character

See Also
ALLTRIM() Function
LTRIM() Function
STR() Function
RTRIM() Function
