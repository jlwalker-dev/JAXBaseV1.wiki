ISNULL(eExpression)


Remarks
Returns a value of true (.T.) if the expression is .NULL.

Parameters
eExpression
Expression to check

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

eNullValue=.NULL
? ISNULL(eNullValue)	&& Returns .T.
? TYPE('eNullValue')	&& Returns X
? VARTYPE(eNullValue)	&& Returns X
? eNullValue = null		&& Returns .NULL.


Return Value
Logical

Note
Most JAXBase data types can be set to a null value.  If you set a variable holding an object to .NULL. then the object is released and the variable now holds a .NULL. value.

NULL, null, .null., and .NULL. are all equivalent values in an expression.

TYPE and VARTYPE return "X" for null values.

See Also
NVL() Function
SET NULL Command
TYPE() Function
VARTYPE() Function
Null Value Handling
