EVALUATE(cExpression)


Status
Slated for Version 0.6

Remarks
Evaluates a character expression.

Parameters
cExpression
Character expression representing an eExpression.

Example
* Demonstrate EVALUATE()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

A="2+3"
? EVALUATE(A)	&& Returns 5

A="2>3"
? EVALUATE(A)	&& Returns .F.

B=7
A="B+2"
? EVALUATE(A)	&& Returns 9

Return Value
JAXBase data type or object

Note
cExpression must represent a valid JAXBase expression or an error will be generated.

Maximum cExpression length is 255 characters.

EVALUATE() is usually faster than macro substitution, so use it whenever possible.

See Also
TYPE() Function
VARTYPE() Function
