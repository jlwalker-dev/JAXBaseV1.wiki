NVL(eExpression1, eExpression2)


Remarks
Returns a non-null value from two expressions.

Parameters
eExpression1, eExpression2
NVL() returns eExpression2 if eExpression1 is null, otherwise returns eExpression1.

Example
* Demonstrate NVL
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

mNul=.NULL.
? NVL(mNul,"Not Null")


Return Value
JAXBase data type or object

Note
Use the NVL() function to prevent NULL values from being used where it is not supported or not relevant.

See Also
ISNULL() Function
SET NULL Command
