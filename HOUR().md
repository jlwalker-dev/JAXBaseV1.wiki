HOUR(dExpression | tExpression)



Remarks
Returns the hour from a DateTime expression.

Parameters
dExpression
Expression holding a Date value.

tExpression
Expression holding a DateTime value.

Example
* Demonstrate HOUR()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? HOUR(DATETIME())


Return Value
Numeric

Note
If dExpression is provided, HOUR() always returns 0.

The return value is always based on the 24 hour clock.

See Also
DATE()
DATETIME()
GETDATE()
GETTIME()
TIME()
