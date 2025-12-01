DAY(dExpression | tExpression)<br>

### Remarks
Returns the numeric day of the month for a given Date or DateTime value.<br>

### Parameters
dExpression<br>
Date expression used to return the name of the month.<br>

**tExpression**<br>
DateTime expression used to return the name of the month.<br>

### Example
>`* Demonstrate DAY()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`? DAY({09/05/2025})			&& Displays 5`<br>
>`? DOW({09/05/2025})			&& Displays 6`<br>
>
>`? DAY({11/22/1963})			&& Displays 22`<br>
>`? DOW({11/22/1963})			&& Displays 6`<br>
>
>`? DAY({01-02-2001 00:00:01})	&& Displays 2`<br>
>`? DOW({01-02-2001 00:00:01})	&& Displays 3`<br>

### Return Value
Numeric<br>

### Note
Returns a number from 1 to 31 for a valid date or 0 for an invalid date.<br><br>

### See Also
[[CDOW()]] Function<br>
[[DOW()]] Function<br>
[[SET FDOW]] Command<br>
[[SET FWEEK]] Command<br>
