ALEN(ArrayName [,nArrayAttribute])


Remarks
Returns the number of elements, rows, or columns in an array.

Parameters
ArrayName
Name of the array you wish to check.

nArrayAttributes
Numeric expression that is used to determine if ALEN() returns the number of elements, rows, or columns.

Value | Description
-- | --
0 | Returns the number of elements.  This is the default and the same as if you   did not specify an attribute.
1 | Returns the number of rows or elements.
2 | Returns the number of columns.

Example
DIMENSION aTest[5,7]
? ALEN(aTest)		&& Returns 35
? ALEN(aTest,1)	&& Returns 5
? ALEN(aTest,2)	&& Returns 7


Returns
Numeric

Note
If you only provide the array name, ALEN() returns the number of elements.
Specifying the nArrayAttribute of 2 on a one-dimensional array returns 0.

See Also
ADEL( ) Function
ADIR( ) Function
AELEMENT( ) Function
AINS( ) Function
ASUBSCRIPT( ) Function
DIMENSION Command
