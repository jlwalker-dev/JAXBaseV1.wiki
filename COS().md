COS(nExpression)<br>


### Remarks
Returns the cosine of a numeric expression.<br><br>

### Parameters
**nExpression**<br>
Numeric expression used by the COS() function.<br><br>

### Example
>`* Demonstrate COS()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`? COS(0)	&& Displays 1.00`<br>
>`? COS(PI())	&& Displays -1.00`<br>
>`? COS(45)	&& Displays 0.53`<br>
>`? COS(1024)	&& Displays 0.99`<br>


### Return Value
Numeric<br><br>

### Note
COS() returns readians.  Use DTOR() to convert an angle from degrees to radians and RTOD() to convert radians to degrees.<br>

The number of decimal places returned is dictated by SET DECIMALS.  The value COS() returns is between -1 and +1 inclusive.<br><br>

### See Also
[[ACOS()]] Function<br>
[[DTOR()]] Function<br>
[[RTOD()]] Function<br>
[[SET DECIMALS]] Command<br>
[[SIN()]] Function<br>
[[TAN()]] Function<br>
