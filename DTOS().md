DTOS(dExpression | tExpression)


Remarks
Returns a date as a string of numbers in year month date format.

Parameters
dExpression
Date expression used to create the return value.

tExpression
DateTime expression used to create the return value.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? DTOS(DATE())	&& Returns date portion
? DTOS(DATETIME())	&& Returns date portion


Return Value
Character

Note
This function is useful for indexing Date or DateTime fields.

The format of the returned string is yyyymmdd and is not affected by the SET CENTURY setting.

See Also
DATE() Function
DYM() Function
DATETIME() Function
CTOD() Function
DTOC() Function
DTOT() Function
