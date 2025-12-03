SECONDS([tDate | cTime])<br>


### Remarks
Returns the number of seconds since midnight.<br><br>

### Parameters
**tDate**<br>
Expression that contains a DateTime Value<br>

**cTime**<br>
Character expression that contains a Time value in  12 or 24 hour format.<br><br>

### Example

	* Demonstrate SECONDS()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? SECONDS()
	? SECONDS({01/31/2025 01:00:45})	&& Displays 3645
	? SECONDS("12:14:00 PM")		&& Displays 44040
	? SECONDS("12:14 PM")		&& Displays 44040
	? SECONDS("13:45:18")		&& Displays 49518


### Return Value
Numeric<br><br>

### Note
If parameter is omitted, returns the current number of seconds since midnight.  If a valid parameter is provided, returns the number of seconds from midnight represented by that value.  SECONDS() will accept a Date value, but will always return 0.<br><br>

### See Also
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[HOUR()]] Function<br>
[[MINUTE()]] Function<br>
[[TIME()]] Function<br>
[[Seconds Property]]<br>
