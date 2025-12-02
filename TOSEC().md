TOSEC(cTime | tTime)


Status
Slated for Version 0.6

Remarks
Returns a numeric value indicating number of seconds since midnight for the specified value.

Parameters
cTime
Expression containing the time value as a string in either 12 or 24 hour format.
tTime
Expression containing the DateTime value to convert.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
ACTIVATE CONSOLE
CLEAR

? TOSEC(DATETIME())
? TTOD("01:14:15 AM")
? TTOD("13:14:15")
? TTOD("01:14")
? TTOD("13:14")


Return Value
Date

See Also
DATE() Function
DATETIME() Function
HOUR() Function
MINUTE() Function
SEC() Function
SECONDS() Function
SET CENTURY Command
SET HOUR Command
SET SECOND Command
TIME() Function
TTOC() Function
