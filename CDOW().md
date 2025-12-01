CDOW(dExpression | tExpression)<br>


### Remarks
Returns day of week from the provided Date or DateTime expression.<br><br>

### Parameters
**dExpression**<br>
Date expression that is used to return the day of the week.<br>

**tExpression**<br>
DateTime expression that is used to return the day of the week.<br><br>

### Example
>`* Demonstrate DOW()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`SET STRICT DATE TO 0`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`? DOW({09/05/2025})	&& Displays Friday`<br>


### Return Value
Character<br><br>

### Note
CDOW() returns the proper name of the day of the week in question.<br><br>

### See Also
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[DAY()]] Function<br>
[[DOW()]] Function<br>
[[SET FDOW]] Command<br>
[[SET FWEEK]] Command<br>
