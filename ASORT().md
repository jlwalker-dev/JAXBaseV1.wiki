ASORT(ArrayName [, nStartElement [, nNumberSorted [, nSortOrder [, nFlags]]])


Status
Slated for Version 0.6

Remarks
Sorts elements in an array in ascending or descending order.  A return value of 1 means a successful sort, while -1 means a problem was encountered.

Parameters
ArrayName
Name of the array that will be sorted.

nStartElement
Numeric expression indicating starting element.  If omitted, 0, or negative in value, then the sort starts at the first element.  If the array is one-dimensional then nStartElement indicates the starting element.  If the array is two-dimensional, then the starting element indicates the row and column based on how JAXBase works with arrays (see How JAXBase Deals with Arrays).

nNumberSorted
Specifies the number of elements to sort in a one-dimensional array or the number of rows to sort in a two-dimensional array.  If 0 or a negative number, all elements or rows are sorted starting at nStartElement.

nSortOrder
Numeric expression for sort order where omitted, 0 or negative is ascending and if any positive value the sort order is descending.

nFlags
A numeric expression indicating case sensitivity where if omitted, 0 or negative means sorting is case-sensitive while a positive value indicates that case insensitive sorting is used.

Example
* Demonstrate ASCAN()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

DIMENSION laToSort[7]
FOR i = 1 TO 7
	laToSort[i]=INT(RAND()*1000)
ENDFOR 

? "Starting values"
DISPLAY MEMORY LIKE laToSort

? "After sorting elements 2 through 6 in descending order"
ASORT(laToSort, 2, 5, 1)
DISPLAY MEMORY LIKE laToSort
Return Value
Numeric

Note
All elements involved in the sort must be of the same data type.

One-dimensional arrays or sorted by their elements.  Two-dimensional arrays are sorted by their rows.

When a two-dimensional array is sorted, the rows are changed to align with the sorted column.


See Also
ACOPY( ) Function
ADEL( ) Function
ADIR( ) Function
AELEMENT( ) Function
AFIELDS( ) Function
AINS( ) Function
ALEN( ) Function
ASCAN( ) Function
How JAXBase Deals with Arrays
