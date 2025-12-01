CMONTH(dExpression | tExpression)<br>


### Remarks
Returns the name of the month for the specified date.<br><br>

### Parameters
**dExpression**<br>
Date expression used to return the name of the month.<br>

**tExpression**<br>
DateTime expression used to return the name of the month.<br><br>



### Example
>`* Demonstrate CMONTH()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET STRICTDATE TO 0`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`? CMONTH({01/01/2025})	&& Displays January`<br>
>`? CMONTH({07/01/2025})	&& Displays July`<br>


### Return Value
Chracter<br><br>

### Note
CMONTH() returns the name of the month as a string in proper noun format.<br><br>

### See Also
[[DATE()]] Function<br>
[[DATETIME()]] Function<br>
[[DMY()]] Function<br>
[[MDY()]] Function<br>
[[MONTH()]] Function<br>
