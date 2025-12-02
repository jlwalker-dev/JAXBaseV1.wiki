STR(nExpression [,nLength [,nDecimals]])


Remarks
Returns a character expression from a numeric with formatting options.

Parameters
nExpression
Numeric expression to convert into a string.

nLength
Numeric expression indicating the length of the string.

nDecimals
Numeric expression indicating the number of decimal places.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? STR(10,6,2)		&& Returns " 10.00"
? STR(99998473,6,2)	&& Returns "***.**"


Return Value
Character

Note
If the number will not fit into the space indicated with nLength, then an invalid number character string will appear with all asterisks.

STR() will round the value displayed if the number of decimals in nExpression exceeds nDecimals.

See Also
VAL() Function
STRCONV() Function
