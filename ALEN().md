ALEN(ArrayName [,nArrayAttribute])<br>


### Remarks
Returns the number of elements, rows, or columns in an array.<br>

### Parameters
**ArrayName**<br>
Name of the array you wish to check.<br>

### nArrayAttributes<br>
Numeric expression that is used to determine if ALEN() returns the number of elements, rows, or columns.<br>

Value | Description
-- | --
0 | Returns the number of elements.  This is the default and the same as if you   did not specify an attribute.
1 | Returns the number of rows or elements.
2 | Returns the number of columns.

### Example
>`DIMENSION aTest[5,7]`<br>
>`? ALEN(aTest)		&& Returns 35`<br>
>`? ALEN(aTest,1)	&& Returns 5`<br>
>`? ALEN(aTest,2)	&& Returns 7`<br>

<br>

### Returns
Numeric<br><br>

### Note
If you only provide the array name, ALEN() returns the number of elements.<br>

Specifying the nArrayAttribute of 2 on a one-dimensional array returns 0.<br><br>

### See Also
[[ADEL()]] Function<br>
[[ADIR()]] Function<br>
[[AELEMENT()]] Function<br>
[[AINS()]] Function<br>
[[ASUBSCRIPT()]] Function<br>
[[DIMENSION]] Command<br>
