VAL(cExpression)


Remarks
Convert a string into a numeric expression.

Parameters
cExpression
Character expression to convert into a numeric expression.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? VAL("1")
? VAL("33.14")
? VAL("ABC")


Return Value
Numeric

Note
If the character expression does not contain a numeric value, 0 is returned.

See Also
SET DECIMALS Command
STR() Function
