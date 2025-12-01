LOG(nExpression)


Status
Slated for Version 0.6

Remarks
Returns the natural logarithm of the specified numeric expression.

Parameters
nExpression
The numeric expression to which you want to get the logarithmic value.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? LOG(1)	&& Displays 0.00
? LOG(100)	&& Displays 4.61
? LOG(1000)	&& Displays 6.91


Return Value
Numeric

Note
The base for the natural logarithm is the constant e.

The number of decimal places returned is specified by the SET DECIMALS command.

See Also
EXP() Function
LOG10() Function
SET DECIMALS Command
