VARTYPE(eExpression)


Remarks
Returns the data type of the expression

Parameters
eExpression
Expression for which a type is returned.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

a=7

? VARTYPE(1+2)	&& Returns N
? VARTYPE(a)		&& Returns N
? VARTYPE("a")	&& Returns C


Return Value
Character

Note
The possible values returned are as follows.

Value | Description
-- | --
A | Array – must include element information to get type
C | Character, Varchar, Varchar (binary)
D | Date
G | General
L | Logical
M | Memo field
N | Numeric, Float, Double, or Integer
O | Object
Q | Varbinary field
T | DateTime
U | Unidentified
W | Blob field
X | Null
Y | Currency Field

See Also
DATE() Function
DATETIME() Function
EVALUATE() Function
VARTYPE() Function
ISNULL() Function

