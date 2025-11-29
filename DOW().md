DOW(dExpression | tExpression [, nFirstDayOfWeek])


Remarks
Returns a numeric day-of-the-week value from a Date or DateTime expression

Parameters
dExpression
Date expression used to get the DOW() value

tExpression
DateTime expression used to get the DOW() value

nFirstDayOfWeek
Accepted, but slated for Version 2.  Currently, Sunday is the first day of the week.

Value | Description
-- | --
0 | Whatever day is set for first-day-of-the-week in the   regional settings (default as of Ver 2)
1 | Sunday (default prior to Version 2)
2 | Monday
3 | Tuesday
4 | Wednesday
5 | Thursday
6 | Friday
7 | Saturday

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

? DOW(DATE())
? DOW(DATETIME())


Return Value
Numeric

See Also
CDOW() Function
DAY() Function
DATE() Function
DATETIME() Function
SET FDOW Command
SET FWEEK Command
WEEK() Function
