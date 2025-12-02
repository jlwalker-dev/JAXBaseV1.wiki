MINUTE(tExpression | dExpression)


Remarks
Returns the minute portion of the specified DateTime value.

Parameters
tExpression
DateTime value to get the MINUTE() value

dExpression
Date value to get the MINUTE() value

Example 

	* Demonstrate MINUTE()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? MINUTE(DATETIME())


Return Value
Numeric

Note
The minute value of a Date value is always 0.

See Also
CTOT() Function
DATE() Function
DATETIME() Function
DTOT() Function
HOUR() Function
SEC() Function
SET SECONDS Command
TIME() Function
