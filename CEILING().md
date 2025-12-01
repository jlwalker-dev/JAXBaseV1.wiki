CEILING(nExpression)<br>


### Remarks
Returns the next highest integer that is greater than or equal to nExpression.<br><br>

### Parameters
**nExpression**<br>
Numeric expression used by CEILING() to get the next highest integer.<br><br>

Example
>`* Demonstrate CEILING()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`? CEILING(10)		&& Displays 10`<br>
>`? CEILING(10.01)	&& Displays 11`<br>
>`? CEILING(-10.1)	&& Displays -10`<br>

### Return Value
Numeric<br><br>

### Note
CEILING() rounds a number with a fractional decimal component to the next highest integer.<br><br>

### See Also
[[FLOOR()]] Function<br>
[[ROUND()]] Function<br>

