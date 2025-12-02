RTRIM(cExpression, [cExpr2 [, cExpr3...]])


Remarks
Remove the blank spaces from the right side of the expression.

Parameters
cExpression
Character expression to use in RTRIM()

cExpr2 [, cExpr3…]


Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? LEN(RTRIM("HELLO WORLD!         "))


Return Value
Character

See Also
ALLTRIM() Function
LTRIM() Function
STR() Function
TRIM() Function
