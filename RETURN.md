RETURN [eExpression]


Remarks
Returns a value to the calling statement.

Parameters
eExpression
Expression to return to the calling statement.

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? TEST1(1,2)
RETURN

PROCEDURE TEST1
PARAMETERS A,B
RETURN A+B


Note
If there is no eExpression to return, the true (.T.) value is returned by default.

See Also
DO Command
User Defined Functions

