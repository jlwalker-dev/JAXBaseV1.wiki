SEC(tDate | cTime)


Remarks
Returns the seconds portion from a DateTime expression.

Parameters
tDate
Expression holding a DateTime value

cTime
Character expression containing a time value.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? SEC(DATETIME())


Return Value
Numeric

Note
SEC() will accept a Date expression, but the result will always be 0.

See Also
DATETIME() Function
HOUR() Function
MINUTE() Function
SET SECONDS Command
