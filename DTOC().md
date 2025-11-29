DTOC(dExpression | tExpression)


Remarks
Returns the Date or DateTime in the regional format.

Parameters
dExpression
Date expression used to return the value.

tExpression
DateTime expression used to return the value.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CENTURY ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

SET DATE TO AMERICAN
? DTOC(DATE())	&& Returns date in mm-dd-yyyy format

SET DATE TO BRITISH
? DTOC(DATE())	&& Returns the date in dd-mm-yyyy format


Return Value
Character

Note
The year will be displayed as yy if CENTURY is OFF.

If a DateTime value is provided, only the date portion will be displayed.

See Also
CTOD() Function
SET CENTURY Command
SET DATE Command
TTOC() Funciton
