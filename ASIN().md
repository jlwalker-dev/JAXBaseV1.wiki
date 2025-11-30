ASIN(nExpression)<br>


### Remarks
Returns in radians the arc sine of a numeric expression.<br>

### Parameters
**nExpression**<br>
A numeric expression ranging from +1 to -1.<br>


### Return Value
Numeric<br>

### Note
If the array name does not exist, it will be created.  If the array name already exists, it will be overwritten and the corresponding number of rows created, or 0 if none were created.  If no rows are created, the array will not be created, and if the array name already exists, it will not be changed.<br>

The value ASIN( ) returns can range from –pi/2 through +pi/2 ( –1.57079 to 1.57079). <br>

The number of decimal places in the display of the result can be specified with SET DECIMALS.<br>

Use RTOD() to convert radians to degrees.<br>

### See Also
[[RTOD()]] Function<br>
[[SET DECIMALS]] Command<br>
[[SIN()]] Function<br>
