ASUBSCRIPT(ArrayName, nElementNumber, nSubscript)


Remarks
Returns the row or column number of the indicated element.

Parameters
ArrayName
Name of the array in question.

nElementNumber
Numeric expression indicating which element to test.

nSubscript
Numeric expression where 1 is for row and 2 is for column.  
If the array is one dimensional and nSubscript is 1, then 1 is always returned, while a value of 2 for nSubscript will return the nElement number as single-dimension arrays are treated as two-dimensional with one row.

Example
* Demonstrate ASUBSCRIPT()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE

CLEAR
DIMENSION laToSort[7]

? ASUBSCRIPT[laToSort,5,1]  && Returns 5
? ASUBSCRIPT[laToSort,5,2]  && Returns 0

DIMENSION laToSort[7,3]
? ASUBSCRIPT[laToSort,15,1] && Returns 3
? ASUBSCRIPT[laToSort,15,2] && Returns 1


Return Value
Numeric

Note
Two-dimensional arrays can be represented using [row,column] notation or [element] notation.  Please see How JAXBase Deals with Arrays for more information.
If you give an nElementNumber that indicates a position outside of the array, an error will be generated.
 
See Also
ADEL( ) Function
ADIR( ) Function
AELEMENT( ) Function
AFIELDS( ) Function
AINS( ) Function
ALEN( ) Function
ASCAN( ) Function
ASORT( ) Function
DIMENSION Command
DISPLAY MEMORY Command
How JAXBase Deals with Arrays
