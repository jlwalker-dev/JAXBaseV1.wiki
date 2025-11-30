ASORT(ArrayName [, nStartElement [, nNumberSorted [, nSortOrder [, nFlags]]])<br>


### Remarks
Sorts elements in an array in ascending or descending order.  A return value of 1 means a successful sort, while -1 means a problem was encountered.<br>

### Parameters
**ArrayName**<br>
Name of the array that will be sorted.<br>

**nStartElement**<br>
Numeric expression indicating starting element.  If omitted, 0, or negative in value, then the sort starts at the first element.  If the array is one-dimensional then nStartElement indicates the starting element.  If the array is two-dimensional, then the starting element indicates the row and column based on how JAXBase works with arrays (see How JAXBase Deals with Arrays).<br>

**nNumberSorted**<br>
Specifies the number of elements to sort in a one-dimensional array or the number of rows to sort in a two-dimensional array.  If 0 or a negative number, all elements or rows are sorted starting at nStartElement.<br>

**nSortOrder**<br>
Numeric expression for sort order where omitted, 0 or negative is ascending and if any positive value the sort order is descending.<br>

**nFlags**<br>
A numeric expression indicating case sensitivity where if omitted, 0 or negative means sorting is case-sensitive while a positive value indicates that case-insensitive sorting is used.<br><br>

### Example
>`* Demonstrate ASCAN()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`DIMENSION laToSort[7]`<br>
>`FOR i = 1 TO 7`<br>
>`	laToSort[i]=INT(RAND()*1000)`<br>
>`ENDFOR `<br>
>
>`? "Starting values"`<br>
>`DISPLAY MEMORY LIKE laToSort`<br>
>
>`? "After sorting elements 2 through 6 in descending order"`<br>
>`ASORT(laToSort, 2, 5, 1)`<br>
>`DISPLAY MEMORY LIKE laToSort`<br>


### Return Value
Numeric<br>

### Note
All elements involved in the sort must be of the same data type.<br>

One-dimensional arrays or sorted by their elements.  Two-dimensional arrays are sorted by their rows.<br>

When a two-dimensional array is sorted, the rows are changed to align with the sorted column.<br>


### See Also
[[ACOPY()]] Function<br>
[[ADEL()]] Function<br>
[[ADIR()]] Function<br>
[[AELEMENT()]] Function<br>
[[AFIELDS()]] Function<br>
[[AINS()]] Function<br>
[[ALEN()]] Function<br>
[[ASCAN()]] Function<br>
[[How JAXBase Deals with Arrays]]<br>
