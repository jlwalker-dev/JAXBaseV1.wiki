DYM(dExpression | tExpression)


Remarks
Returns a date in the dd-Month-year format.

Parameters
dExpression
Date expression to convert.

tExpression
DateTime expression to convert.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CENTURY ON
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? DYM(DATETIME())	&& Returns current date in dd-Month-yyyy formate
? DYM({09/06/2025})	&& Returns 06-September-2025


Return Value
Character

Note
Returns the date portion of the expression in the dd-Month-yyyy format if CENTURY is set on.
Returns the date portion of the expression in the dd-Month-yy format if CENTURY is set OFF.
Returns an empty character value if an error occurs.
The month name is not abbreviated.

See Also
DATE() Function
DATETIME() Function
MDY() Function
SET CENTURY Command
SET DATE Command
