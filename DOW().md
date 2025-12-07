DOW(dExpression | tExpression [, nFirstDayOfWeek])<br>


### Remarks
Returns a numeric day-of-the-week value from a Date or DateTime expression<br><br>

### Parameters
**dExpression**<br>
Date expression used to get the DOW() value<br>

**tExpression**<br>
DateTime expression used to get the DOW() value<br>

**nFirstDayOfWeek**<br>
Accepted, but slated for Version 2.  Currently, Sunday is the first day of the week.<br>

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

### Example

	* Demonstrate 
	CLEAR ALL
	CLOSE ALL
	SET EXCLUSIVE ON
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR

	? DOW(DATE())
	? DOW(DATETIME())


### Return Value
Numeric<br><br>

### Notes
Because the Gregorian Calendar did not become widely adopted in most of Europe and its colonies until 1752, any date before 1/1/1752 will return a value of 0.<br><br>

### See Also
[[CDOW()]] Function<br>
[[DAY()]] Function<br>
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[DOY()]] Function<br>
[[SET FDOW]] Command<br>
[[SET FWEEK]] Command<br>
[[WEEK()]] Function<br>
