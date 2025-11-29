EVL(eExpression1, eExpression2)


Status
Slated for Version 0.6

Remarks
Returns a non-empty value of two expressions.

Parameters
eExpression1
JAXBase expression to evaluate.

eExpression2
JAXBase expression to return if eExpression1 evaluates to an empty value.

Example
* Demonstrate EVL()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? EVL("",1)	&& Returns 1
? EVL(1,7)	&& Returns 1


Return Value
JAXBase data type or object

Note
eExpression2 does not have to be of the same data type as eExpression1.

If eExpression1 evaluates to an empty value, then eExpression2 is returned.

See Also
EMPTY() Function
