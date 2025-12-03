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
1 | Returns expression suitable for indexing in the format _yyyymmddhhmmss_.<br>Hours are expressed in military time.<br>SET CENTURY, SET HOUR, SET SECONDS settings do not   affect the result.
2 | Returns the time expression in the format _hh:mm:ss_ or _hh:mm:ss AM/PM_<br>SET SECONDS will affect if the :ss portion is returned.<br>SET HOUR will affect if it returns military time or standard AM/PM time.
3 | Returns the DateTime expression in the format _yyyy-mm-ddThh:mm:ss_ which is useful when setting a date in a SQL backend database.<br>Hours are expressed in military time.<br>SET CENTURY, SET HOUR, SET SECONDS settings do not   affect the result.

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

### Return Value
Character<br><br>

 
### Note
An invalid parameter sent as either parameter returns an empty value.<br>

TTOC() will also accept a Date value, but the time is allays returned as midnight (00:00:00).<br><br>

### See Also
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[HOUR()]] Function<br>
[[MINUTE()]] Function<br>
[[SEC()]] Function<br>
[[SECOND()]] Function<br>
[[SET HOURS]] Command<br>
[[SET DATE]] Command<br>
[[SET SECONDS]] Command<br>
[[TIME()]] Function<br>
[[TOSEC()]] Function<br>
[[TTOD()]] Function<br>
