AELEMENT(ArrayName, nRowSubscript [, nColumnSubscript])<br>


### Remarks
Returns the element number of an array from the provided subscript information.<br>

### Parameters
**Arrayname**<br>
Name of the array whose element you want returned.<br>

**nRowSubscript**<br>
A numeric expression indicating the row of a two-dimensional array or the element of a one-dimensional array.<br>

**nColumnSubscript**<br>
A numeric expression indicating the column of a two-dimensional array.<br><br>

### Example
>`* Demonstrate the AELEMENT() function`<br>
>`DIMENSION aTest1[3,7]`<br>
>
>`? AELEMENT(aTest1,2,3)	&& Returns 10`<br>
>`? AELEMENT(aTest1,3,7)	&& Returns 21`<br>


### Returns
Numeric<br>

### Note
AELEMENT() with invalid subscript references generates and error.<br>
AELEMENT() with a missing column on a two-dimensional array will generate an error.<br>
AELEMENT() on a one-dimensional array will return the same number as the nRowSubscript.<br>
Attempting to use AELEMENT against a non-array variable or property will generate an error.<br>

All arrays are stored as one-dimensional arrays in JAXBase.  A two-dimensional array can be addressed as a two-dimensional array or as a one-dimensional array.  Elements in a two-dimensional array start at 1,1 and move right across the row, then down a row and at column 1.  As an example, a two-dimensional array named aTest with 2 columns and 2 rows is arranged in memory as:<br>

### Array aTest

Row | Col | Element<br>
 == | == | ==
1 | 1 | 1<br>
1 | 2 | 2<br>
2 | 1 | 3<br>
2 | 2 | 4<br>

Thus, the above two-dimensional array can be represented as aTest[3] or aTest[2,1] to get the same element value.<br>

### See Also
[[ADEL()]] Function<br>
[[ADIR()]] Function<br>
[[AFIELDS()]] Function<br>
[[AINS()]] Function<br>
[[ALEN()] Function<br>
[[ASCAN()]] Function<br>
[[ASORT()]] Function<br>
[[ASUBSCRIPT()]] Function<br>
[[DIMENSION]] Command<br>
[[DISPLAY MEMORY]] Command<br>
[[How JAXBase Deals with Arrays]]<br>

