DATE([nYear, nMonth, nDay])<br>


### Remarks
Returns the operating system Date value or creates a Y2K compliant Date value.<br><br>

### Parameters
**nYear**<br>
A numeric value between 1 and 9999.<br>

**nMonth**<br>
A numeric value between 1 and 12 for month.<br>

**nDay**<br>
A numeric value for the date between 1 and 31.<br><br>

### Example
>`* Demonstrate DATE()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET DATE TO AMERICAN`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`? DATE()		&& Returns today's date`<br>
>`? Date(2005,12,31)	&& Returns 12/31/2005`<br>

<br>

### Return Value
Date value type<br><br>

### Note
If the combined year, month, and day values do not combine into a valid date (example: 02/31/2025) then a blank date ({  /  /    }) is returned.<br><br>

### See Also
[[CTOD()]] Function<br>
[[DATETIME()]] Function<br>
[[DTOC()]] Function<br>
[[SET CENTURY]] Command<br>
[[SET DATE]] Command<br>
