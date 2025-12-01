ISBLANK(eExpression)


Remarks
Determines if an expression is blank or empty.

Parameters
eExpression
JAXBase data type expression.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? ISBLANK(0)
? ISBLANK("")
? ISBLANK(CHR(0))
? ISBLANK({//})


Return Value
Logical

Note
ISBLANK() returns a logical true (.T.) value based on the following.
