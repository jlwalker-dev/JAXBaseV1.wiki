INLIST(eExpression1, eExpression2 [, eExpression3 ..])


Remarks
Indicates if an expression matches an of a set of expressions.

Parameters
eExpression1
Expression to test.

eExpression2 [,eExpresion3…]
List of expressions to test against.

Example
* Demonstrate INLIST()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? INLIST("C","A","B","C","D","E")
? INLIST("c","A","B","C","D","E")


Return Value
Logical

Note
Returns true (.T.) if the first expression matches one of included list elements.

All expressions must be of the same type.

INLIST() is case sensitive.

See Also
$ Operator
BETWEEN() Function
AT() Function
ATLINE() Function
OCCURS() Function
RAT() Function
RATLINE() Function
