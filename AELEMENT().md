AELEMENT(ArrayName, nRowSubscript [, nColumnSubscript])


Remarks
Returns the element number of an array from the provided subscript information.

Parameters
Arrayname
Name of the array whose element you want returned.

nRowSubscript
A numeric expression indicating the row of a two-dimensional array or the element of a one-dimensional array.

nColumnSubscript
A numeric expression indicating the column of a two-dimensional array.

Example
* Demonstrate the AELEMENT() function
DIMENSION aTest1[3,7]

? AELEMENT(aTest1,2,3)	&& Returns 10
? AELEMENT(aTest1,3,7)	&& Returns 21


Returns
Numeric

Note
AELEMENT() with invalid subscript references generates and error.
AELEMENT() with a missing column on a two-dimensional array will generate an error.
AELEMENT() on a one-dimensional array will return the same number as the nRowSubscript.
Attempting to use AELEMENT against a non-array variable or property will generate an error.

All arrays are stored as one-dimensional arrays in JAXBase.  A two-dimensional array can be addressed as a two-dimensional array or as a one-dimensional array.  Elements in a two-dimensional array start at 1,1 and move right across the row, then down a row and at column 1.  As an example, a two-dimensional array named aTest with 2 columns and 2 rows is arranged in memory as:

Array aTest

Row	Col	Element
1	1	1
1	2	2
2	1	3
2	2	4

Thus, the above two-dimensional array can be represented as aTest[3] or aTest[2,1] to get the same element value.

See Also
ADEL( ) Function
ADIR( ) Function
AFIELDS( ) Function
AINS( ) Function
ALEN( ) Function
ASCAN( ) Function
ASORT( ) Function
ASUBSCRIPT( ) Function
DIMENSION Command
DISPLAY MEMORY Command
How JAXBase Deals with Arrays

