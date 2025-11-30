ASUBSCRIPT(ArrayName, nElementNumber, nSubscript)<br>


### Remarks
Returns the row or column number of the indicated element.<br>

### Parameters
**ArrayName**<br>
Name of the array in question.<br>

**nElementNumber**<br>
Numeric expression indicating which element to test.<br>

**nSubscript**<br>
Numeric expression where 1 is for row and 2 is for column. <br>
 
If the array is one dimensional and nSubscript is 1, then 1 is always returned, while a value of 2 for nSubscript will return the nElement number as single-dimension arrays are treated as two-dimensional with one row.<br>

### Example
>`* Demonstrate ASUBSCRIPT()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>
>`CLEAR`<br>
>`DIMENSION laToSort[7]`<br>
>
>`? ASUBSCRIPT[laToSort,5,1]  && Returns 5`<br>
>`? ASUBSCRIPT[laToSort,5,2]  && Returns 0`<br>
>
>`DIMENSION laToSort[7,3]`<br>
>`? ASUBSCRIPT[laToSort,15,1] && Returns 3`<br>
>`? ASUBSCRIPT[laToSort,15,2] && Returns 1`<br>


### Return Value
Numeric<br><br>

### Note
Two-dimensional arrays can be represented using [row,column] notation or [element] notation.  Please see How JAXBase Deals with Arrays for more information.<br>

If you give an nElementNumber that indicates a position outside of the array, an error will be generated.<br><br>
 
### See Also
[[ADEL()]] Function<br>
[[ADIR()]] Function<br>
[[AELEMENT()]] Function<br>
[[AFIELDS()]] Function<br>
[[AINS()]] Function<br>
[[ALEN()]] Function<br>
[[ASCAN()]] Function<br>
[[ASORT()]] Function<br>
[[DIMENSION]] Command<br>
[[DISPLAY MEMORY Command]]<br>
[[How JAXBase Deals with Arrays]]<br>
