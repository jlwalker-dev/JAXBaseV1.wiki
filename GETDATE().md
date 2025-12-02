GETDATE([lDateOnly, [dExpression | tExpression]])<br>


### Remarks
Opens the Date/Time dialog and return a Dates or DateTime value based lDateOnly setting.<br><br>

### Parameters
**lDateOnly**<br>
Logical expression, if true (.T.) limits entry to a Date value, otherwise accepts Date and Time entry.<br>

**dExpression**<br>
Date expression for the starting date.<br>

**tExpression**<br>
DateTime expression for the starting date and time.<br><br>

### Example

	* Demonstrate GETDATE()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR

	? GETDATE()


### Return Value
Date value if lDateOnly is true (.T.) and DateTime value if lDateTime is false (.F.) or omitted.<br><br>

 
### Note
If lDateOnly is true (.T.), the time controls are greyed out.  Default is false (.F.) allowing the user to also set a time component.<br>

If dExpression is provided and lDateOnly is false (.F.), the time component defaults to midnight.<br>

If no Date or DateTime expression is provided, the current OS time is assumed.  The time component is affected by SET HOURS command.<br><br>

### See Also
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[GETTIME()]] Function<br>
