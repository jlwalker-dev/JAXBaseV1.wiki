TTOC(tDateTime [, nFlag])


Remarks
Converts the given DateTime value to a formatted string.

Parameters
tDateTime
Expression holding the DateTime value to convert.

nFlag
Numeric expression indicating format.

Value | Description
-- | --
0 or ommitted | Returns the expression in the current regional format.<br>SET CENTURY, SET HOUR, and SET SECONDS affect the   result.
1 | Returns expression suitable for indexing in the format _yyyymmddhhmmss_.<br>Hours are expressed in military time.<br>SET CENTURY, SET HOUR, SET SECONDS settings do not   affect the result.
2 | Returns the time expression in the format _hh:mm:ss_ or _hh:mm:ss AM/PM_<br>SET SECONDS will affect if the :ss portion is returned.<br>SET HOUR will affect if it returns military time or standard AM/PM time.
3 | Returns the DateTime expression in the format _yyyy-mm-ddThh:mm:ss_ which is useful when setting a date in a SQL backend database.<br>Hours are expressed in military time.<br>SET CENTURY, SET HOUR, SET SECONDS settings do not   affect the result.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? TTOC(DATETIME())
? TTOC(DATETIME(),1)
? TTOC(DATETIME(),2)
? TTOC(DATETIME(),3)

Return Value
Character

 
Note
An invalid parameter sent as either parameter returns an empty value.

TTOC() will also accept a Date value, but the time is allays returned as midnight (00:00:00).

See Also
DATE() Function
DATETIME() Function
HOUR() Function
MINUTE() Function
SEC() Function
SECOND() Function
SET HOURS Command
SET DATE Command
SET SECONDS Command
TIME() Function
TOSEC() Function
TTOD() Function
