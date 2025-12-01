GETTIME(cTime | nSeconds)


Status
Slated for Version 0.8

Remarks
Opens the Time dialog and returns a character Time value.

Parameters
cTime
Character expression in a valid 12 or 24 hour format.

nSeconds
A numeric expression from 0 to 86399 representing 00:00:00 to 23:59:59.

Example
* Demonstrate GETTIME()
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

SET HOURS TO 12
? GETTIME()

SET HOURS TO 24
? GETTIME(TIME())


Return Value
Character

 
Note
If no Time expression is provided, the current OS time is assumed.   

The time format is affected by SET HOURS command.  The value returned will be in either the 12 or 24 hour format, based on the SET HOURS setting.

See Also
DATE() Function
DATETIME() Function
GETTIME() Function
SET DATE Command
SET HOURS command
TTOSEC()
