REPLICATE(cExpression, nTimes)


Remarks
Returns a string of specified characters repeated a specified number of times.

Parameters
cExpression
Character expression containing one or more characters.

nTimes
Numeric expression containing the number of times to repeat cExpression.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? REPLICATE("+====",10)


Return Value
Character

Note
The maximum length of the resulting character string is limited to available memory.

See Also
SPACE() Function
CLEAR Commands
