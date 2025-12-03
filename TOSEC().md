TOSEC(cTime | tTime)<br>


### Remarks
Returns a numeric value indicating number of seconds since midnight for the specified value.<br><br>

### Parameters
**cTime**<br>
Expression containing the time value as a string in either 12 or 24 hour format.<br>

**tTime**<br>
Expression containing the DateTime value to convert.<br><br>

### Example

	* Demonstrate TOSEC()
	CLEAR ALL
	CLOSE ALL
	ACTIVATE CONSOLE
	CLEAR
	
	? TOSEC(DATETIME())
	? TTOD("01:14:15 AM")
	? TTOD("13:14:15")
	? TTOD("01:14")
	? TTOD("13:14")


### Return Value
Date<br><br>

### See Also
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[HOUR()]] Function<br>
[[MINUTE()]] Function<br>
[[SEC()]] Function<br>
[[SECONDS()]] Function<br>
[[SET CENTURY]] Command<br>
[[SET HOUR]] Command<br>
[[SET SECOND]] Command<br>
[[TIME()]] Function<br>
[[TTOC()]] Function<br>
