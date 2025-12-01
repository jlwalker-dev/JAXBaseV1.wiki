DATETIME([nYear, nMonth, nDay [,nHours [,nMinutes , nSeconds]]]])<br>


### Remarks
Returns the operating system DateTime value or creates a Y2K compliant DateTime value.<br><br>

### Parameters
**nYear**<br>
A numeric expression that evaluates to 1 and 9999 representing year.<br>

**nMonth**<br>
A numeric expression that evaluates to 1 and 12 representing month.<br>

**nDay**<br>
A numeric expression that evaluates to 1 and 31 representing day of month.<br>

**nHours**<br>
A numeric expression that evaluates to 0 through 23 representing the hour in military time.<br>

**nMinutes**<br>
A numeric expression that evaluates to 0 through 59 representing minutes.<br>

**nSeconds**<br>
A numeric expression that evaluates to 0 through 59 representing seconds.<br><br>

### Example
>`* Demonstrate DATETIME()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET DATE TO AMERICAN`<br>
>`SET HOUR TO 12`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`? DATETIME()				&& Returns current DateTime from the operating system`<br>
>`? DATETIME(2005,12,31,23,59,59})	&& Returns 12/31/2005 11:59:59 PM`<br>

<br>

### Return Value
DateTime value type<br><br>

### Note
If the combined values do not correspond to a valid DateTime value, then a blank DateTime value ({//::}) is returned.<br><br>

 
### See Also
[[CTOT()]] Function<br>
[[DATE()]] Function<br>
[[DTOT()]] Function<br>
[[HOUR()]] Function<br>
[[SEC()]] Function<br>
[[SECONDS()]] Function<br>
[[SET DATE]] Command<br>
[[SET HOUR]] Command<br>
[[SET SECONDS]] Command<br>
[[SET SYSFORMATS]] Command<br>
[[TIME()]] Function<br>
[[TTOC()]] Function<br>
[[TTOD()]] Function<br>
