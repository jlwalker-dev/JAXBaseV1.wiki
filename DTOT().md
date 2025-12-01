DTOT(dExpression | tExpression)<br>


### Remarks
Turns a Date value into a DateTime value.<br><br>

### Parameters
**dExpression**<br>
Date expression used to create the DateTime value.<br>

**tExpression**<br>
DateTime expression used to create the DateTime value.<br><br>

### Example

	* Demonstrate 
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR

	ltDate=DATE()
	? DTOT(ltDate)	&& Returns DateTime with time portion set to midnight


### Return Value
Character<br><br>

### Note
During conversion, the time portion is always set to midnight of the date.<br>

The SET HOURS command determines how the time is displayed (24 for military, 12 for AM/PM) while the SET CENTURY and SET DATE command determines how the date portion is displayed.<br><br>

### See Also
[[CTOD()]] Function<br>
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[SET DATE]] Command<br>
[[SET HOURS]] Command<br>
[[SET CENTURY]] Command<br>
[[TIME()]] Function<br>
