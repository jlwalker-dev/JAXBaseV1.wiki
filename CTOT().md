CTOT(cExpression)<br>


### Remarks
Convert a character date expression to a DateTime data type.<br><br>

### Parameters
cExpression
Character expression in a recognized DateTime format.  See How JAXBase Handles Dates.<br><br>

### Example
>`* Demonstrate CTOT()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`SET STRICTDATE TO 0`<br>
>`SET HOURS TO 12`<br>
>`SET DATE TO AMERICAN`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`cDate="09/05/2025"`<br>
>`? CTOT(cDate)			&& Displays 09-05-2025 12:00:00 AM`<br>
>`? CMONTH(CTOT(cDate))		&& Displays September`<br>
>`? CTOT("09-05-2025 00:14:16")	&& Displays 09-05-2025 12:14:16 AM`<br>
>`? CTOT("2025-09-05 14:16:18")	&& Displays 09-05-2025 02:16:18 PM`<br>
>
>`SET DATE TO BRITISH
>`? CMONTH(CTOT("05-09-2025 12:05:00 AM"))	&& Displays September


### Return Value
Date<br><br>

### Note
If an invalid date expression is encountered, a blank date value {//::} is returned.<br>

Times are expressed in 12 or 24-hour format, depending on the SET TIME command.  However, if a DateTime expression does not end in AM or PM, the time portion is automatically considered to be 24 hour (military) format.<br><br>

### See Also
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[CMONTH()]] Function<br>
[[SET DATE]] Command<br>
[[SET STRICTDATE]] Command<br>
