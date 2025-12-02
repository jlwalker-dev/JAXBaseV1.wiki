TIME([nExpression | tExpression])


Remarks
Returns the current time or converts a value to the current time.

Parameters
nExpression
Numeric expression containing a value of seconds to convert to a Time string.

tExpression
DateTime expression which will have its Time component returned.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET HOURS TO 12
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? TIME(60)		
? DATETIME(), TIME(DATETIME())


Return Value
Character

Note
If the value of nExpression is less than 0 then an empty character value is returned.  If the value is greater than 86399 then the nExpression % 86400 is used to return the time.  Any digits to the right of the decimal point are rounded off to milliseconds (3 decimal places).

The TIME() command is affected by the SET HOURS command.

If no parameters are included, TIME() returns the current system time from the operating system.

See Also
% Operator
DATETIME() Function
MOD Command
SET HOURS Command
TOSEC() Function
