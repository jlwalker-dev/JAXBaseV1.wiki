TTOC(tDateTime [, nFlag])<br>


### Remarks
Converts the given DateTime value to a formatted string.<br><br>

### Parameters
**tDateTime**<br>
Expression holding the DateTime value to convert.<br>

**nFlag**<br>
Numeric expression indicating format.<br>

Value | Description
-- | --
0 or ommitted | Returns the expression in the current regional format.<br>SET CENTURY, SET HOUR, and SET SECONDS affect the   result.
1 | Returns expression suitable for indexing in the format _yyyyMMddhhmmss_.<br>Hours are expressed in military time.<br>SET CENTURY, SET HOUR, SET SECONDS settings do not   affect the result.
2 | Returns the time expression in the format _hh:mm:ss_ or _hh:mm:ss AM/PM_<br>SET SECONDS will affect if the :ss portion is returned.<br>SET HOUR will affect if it returns military time or standard AM/PM time.
3 | Returns the DateTime expression in the format _yyyy-MM-ddThh:mm:ss_ which is useful when setting a date in a SQL backend database.<br>Hours are expressed in military time.<br>SET CENTURY, SET HOUR, SET SECONDS settings do not affect the result.
4 | Returns the DateTime expression in the format _yyyy-MM-dd HH:mm:ss zzz:zz_ where zzz:zz represents a positive or negative time offset, such as +00:00 or -04:00 based on the timezone of the value passed.  For the NEW YORK time zone on January 1, 2026 at 1pm, it would appear as 2026-01-01 13:00:00 -05:00 while June 7, 2025 at 4pm would appear as 2026-06-07 16:00:00 -04:00.
5 | Returns the DateTime expression in the format _yyyyMMddTHHmmsszzzzz_ which, for Greenwich would appear as 20260103T000000+0000 for midnight on January 3, 2026.

### Example

	* Demonstrate TTOC()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? TTOC(DATETIME())
	? TTOC(DATETIME(),1)
	? TTOC(DATETIME(),2)
	? TTOC(DATETIME(),3)
	
	* Display the current time in NY City
	LOCAL gNYTime AS ZTIME
	SET TIMEZONE OF gNYTime AS NEW_YORK
	? TTOC(gNYTIME,4)
	? TTOC(gNYTIME,5)

### Return Value
Character<br><br>

### Note
An invalid parameter sent as either parameter returns an empty value.<br>

TTOC() will also accept a Date value, but the time is allays returned as midnight (00:00:00).<br><br>

### See Also
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[GETTZ()]] Function<br>
[[GETOFFSET()]] Function<br>
[[HOUR()]] Function<br>
[[MINUTE()]] Function<br>
[[NODA()]] Function<br>
[[SEC()]] Function<br>
[[SECOND()]] Function<br>
[[SET HOURS]] Command<br>
[[SET DATE]] Command<br>
[[SET SECONDS]] Command<br>
[[SET TIMEZONE]] Command<br>
[[TIME()]] Function<br>
[[TOSEC()]] Function<br>
[[TTOD()]] Function<br>
