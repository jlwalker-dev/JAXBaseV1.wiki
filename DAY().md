DAY(dExpression | tExpression)

Remarks
Returns the numeric day of the month for a given Date or DateTime value.

Parameters
dExpression
Date expression used to return the name of the month.

tExpression
DateTime expression used to return the name of the month.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? DAY({09/05/2025})			&& Displays 5
? DOW({09/05/2025})			&& Displays 6

? DAY({11/22/1963})			&& Displays 22
? DOW({11/22/1963})			&& Displays 6

? DAY({01-02-2001 00:00:01})	&& Displays 2
? DOW({01-02-2001 00:00:01})	&& Displays 3

Return Value
Numeric

Note
Returns a number from 1 to 31 for a valid date or 0 for an invalid date.

See Also
CDOW( ) Function
DOW( ) Function
SET FDOW Command
SET FWEEK Command
