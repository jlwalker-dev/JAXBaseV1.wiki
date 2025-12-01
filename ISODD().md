ISODD(nExpression)


Status
Slated for Version 0.6

Remarks
Returns a value of true (.T.) if the integer portion of a numeric expression is not divided evenly by 2.

Parameters
nExpression
Numeric expression to check.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? ISODD(2.3)	&& Returns .T.
? ISODD(201)	&& Returns .F.


Return Value
Logical

Note
ISODD() checks the entire integer portion of the expression.

See Also
INT()
ROUND()
