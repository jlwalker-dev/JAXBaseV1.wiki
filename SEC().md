SEC(tDate | cTime)<br>


### Remarks
Returns the seconds portion from a DateTime expression.<br><br>

### Parameters
**tDate**<br>
Expression holding a DateTime value<br>

**cTime**<br>
Character expression containing a time value.<br>

### Example

	* Demonstrate SEC()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	? SEC(DATETIME())


### Return Value
Numeric<br><br>

### Note
SEC() will accept a Date expression, but the result will always be 0.<br><br>

### See Also
[[DATETIME()]] Function<br>
[[HOUR()]] Function<br>
[[MINUTE()]] Function<br>
[[SET SECONDS]] Command<br>
