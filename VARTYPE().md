VARTYPE(eExpression)<br>


### Remarks
Returns the data type of the expression<br><br>

### Parameters
**eExpression**<br>
Expression for which a type is returned.<br>

### Example

	* Demonstrate VARTYPE()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	a=7
	
	? VARTYPE(1+2)	&& Returns N
	? VARTYPE(a)		&& Returns N
	? VARTYPE("a")	&& Returns C


### Return Value
Character<br><br>

### Note
The possible values returned are as follows.<br><br>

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

### See Also
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[EVALUATE()]] Function<br>
[[VARTYPE()]] Function<br>
[[ISNULL()]] Function<br>

