LOG10(nExpression)


Status
Slated for Version 0.6

Remarks
Returns the common logarithm value of the specified numeric expression.

Parameters
nExpression
The numeric expression to which you want to get the log10 value.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? LOG10(1)	&& Displays 0.00
? LOG10(100)	&& Displays 2.00
? LOG10(1000)	&& Displays 3.00


Return Value
Numeric

Note
The base for the common logarithm is 10.

The number of decimal places returned is specified by the SET DECIMALS command.

See Also
EXP() Function
LOG() Function
SET DECIMALS Command
