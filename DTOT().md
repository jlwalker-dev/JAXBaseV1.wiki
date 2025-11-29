DTOT(dExpression | tExpression)


Remarks
Turns a Date value into a DateTime value.

Parameters
dExpression
Date expression used to create the DateTime value.

tExpression
DateTime expression used to create the DateTime value.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

ltDate=DATE()
? DTOT(ltDate)	&& Returns DateTime with time portion set to midnight


Return Value
Character

Note
During conversion, the time portion is always set to midnight of the date.

The SET HOURS command determines how the time is displayed (24 for military, 12 for AM/PM) while the SET CENTURY and SET DATE command determines how the date portion is displayed.

See Also
CTOD() Function
DATE() Function
DATETIME() Function
SET DATE Command
SET HOURS Command
SET CENTURY Command
TIME() Function
