ACOS(nExpression)><br>


### Remarks
Returns the arc cosine of the numeric expression.<br>

### Parameters
**nExpression**<br>
The numeric expression to use whose arc cosign is returned.  The value of nExpression can start at -1 and go as high as +1.  The value returned ranges from zero to PI (3.14159265)<br><br>

### Example
>`? ACOS(.5)		&& Returns 1.05`<br>
>`? RTOD(ACOS(.5))	&& Returns 60`<br>


### Return Value
Numeric<br><br>

### Note
If the nExpression is out of range, an error will be generated.<br><br>

See Also
[[ASIN()]] Function<br>
[[ATAN()]] Function<br>
[[ATN2()]] Function<br>
[[ACOS()]] Function<br>
[[DTOR()]] Function<br>
[[RTOD()]] Function<br>
[[SIN()]] Function<br>
[[TAN()]] Function<br>
[[SET DECIMALS]] Command<br>
