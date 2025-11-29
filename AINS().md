AINS(ArrayName, nElementNumber [, 2])

Remarks
Inserts an element into a one-dimensional array, or a row or column into a two-dimensional array.

Parameters
ArrayName
Name of element that will be modified.

nElementNumber
Specifies where the new element, row, or column is inserted into the array.

1|2
The value 1 specifies that a row is to be inserted while 2 specifies that a column will be inserted into a two-dimensional array.

Example
DIMENSION aMyArray[5,4]
FOR i=1 to 4
	FOR j=1 to 4
		aMyArray(i,j)=(i-1)*4+j
	ENDFOR
ENDFOR
AINS(aMyArray,2)
AINS(aMyArray,2,2)

The following is displayed:
AMYARRAY    Priv   A  test
   (   1,   1)     N  1           (         1.00000000)
   (   1,   2)     L  .F.
   (   1,   3)     N  2           (         2.00000000)
   (   1,   4)     N  3           (         3.00000000)
   (   2,   1)     L  .F.
   (   2,   2)     L  .F.
   (   2,   3)     L  .F.
   (   2,   4)     L  .F.
   (   3,   1)     N  5           (         5.00000000)
   (   3,   2)     L  .F.
   (   3,   3)     N  6           (         6.00000000)
   (   3,   4)     N  7           (         7.00000000)
   (   4,   1)     N  9           (         9.00000000)
   (   4,   2)     L  .F.
   (   4,   3)     N  10          (        10.00000000)
   (   4,   4)     N  11          (        11.00000000)_

Another way of looking at the results is as follows:

1 | 2 | 3 | 4
-- | -- | -- | --
5 | 6 | 7 | 8
9 | 10 | 11 | 12
13 | 14 | 15 | 16

Becomes

1 | .F. | 2 | 3
-- | -- | -- | --
.F. | .F. | .F. | .F.
5 | .F. | 6 | 7
9 | .F. | 10 | 11

Returns
Numeric: 1 for a successful insert.

Note
Specifying the third parameter with a one-dimensional array will generate an error.
If there is no third parameter when inserting into a two-dimensional array, then a row is inserted.

The array size is not increased.  In a one-dimensional array, the cells starting with nElementNumber are moved toward the end and a value of false (.F.) is inserted at that location. With a two dimensional array, the rows are pushed down and columns are pushed to the right starting at the nElementNumber row or column.  That row or column is then filled with the value false (.F.).

See Also
ACOPY( ) Function
ADEL( ) Function
ADIR( ) Function
AELEMENT( ) Function
ALEN( ) Function
ASUBSCRIPT( ) Function
DIMENSION Command
