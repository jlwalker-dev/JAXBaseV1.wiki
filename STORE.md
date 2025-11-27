STORE eExpression1 [,eExpression2...] TO cVar1 [, cVar2...]


Remarks
Assigns a value to a variable or property, or a list of values to a list of properties.

Parameters
eExpression1 [, eExpression2…]
One or more expressions that evaluate to JAXBase data types, objects, or .NULL.

TO cVar1 [, cVar2…]
One or more character literal names of variables to which the expressions are assigned.

Example
* Demonstrate
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

STORE 0,1,2 TO A,B,C
? A,B,C


Note
There must be the same number of expressions as variable names, or an error will be generated.

If you assign a value to an array instead of an array element, then that value is assigned to all elements of the array.

See Also
Arrays, Variables, and Objects
