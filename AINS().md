AINS(ArrayName, nElementNumber [, 1|2])<br>

### Remarks
Inserts an element into a one-dimensional array, or a row or column into a two-dimensional array.<br><br>

### Parameters
**ArrayName**<br>
Name of element that will be modified.<br>

**nElementNumber**<br>
Specifies where the new element, row, or column is inserted into the array.<br>

**1|2**<br>
The value 1 specifies that a row is to be inserted while 2 specifies that a column will be inserted into a two-dimensional array.<br><br>

### Example
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`DIMENSION aMyArray[5,4]`<br>
>`FOR i=1 to 4`<br>
>`	FOR j=1 to 4`<br>
>`		aMyArray(i,j)=(i-1)*4+j`<br>
>`	ENDFOR`<br>
>`ENDFOR`<br>
>`AINS(aMyArray,2)`<br>
>`AINS(aMyArray,2,2)`<br>
>`DISPLAY MEMORY LIKE aMyArray`<br>

The following is displayed:<br>
>`AMYARRAY    Priv   A  test`<br>
>`   (   1,   1)     N  1           (         1.00000000)`<br>
>`   (   1,   2)     L  .F.`<br>
>`   (   1,   3)     N  2           (         2.00000000)`<br>
>`   (   1,   4)     N  3           (         3.00000000)`<br>
>`   (   2,   1)     L  .F.`<br>
>`   (   2,   2)     L  .F.`<br>
>`   (   2,   3)     L  .F.`<br>
>`   (   2,   4)     L  .F.`<br>
>`   (   3,   1)     N  5           (         5.00000000)`<br>
>`   (   3,   2)     L  .F.`<br>
>`   (   3,   3)     N  6           (         6.00000000)`<br>
>`   (   3,   4)     N  7           (         7.00000000)`<br>
>`   (   4,   1)     N  9           (         9.00000000)`<br>
>`   (   4,   2)     L  .F.`<br>
>`   (   4,   3)     N  10          (        10.00000000)`<br>
>`   (   4,   4)     N  11          (        11.00000000)`<br>

<br>Another way of looking at the results is as follows:<br>

1 | 2 | 3 | 4
-- | -- | -- | --
<b>5 | <b>6 | <b>7 | <b>8
<b>9 | <b>10 | <b>11 | <b>12
<b>13 | <b>14 | <b>15 | <b>16

Becomes

1 | .F. | 2 | 3
-- | -- | -- | --
<b>.F. | <b>.F. | <b>.F. | <b>.F.
<b>5 | <b>.F. | <b>6 | <b>7
<b>9 | <b>.F. | <b>10 | <b>11

### Returns
Numeric: 1 for a successful insert.<br>

### Note
Specifying the third parameter with a one-dimensional array will generate an error.  If there is no third parameter when inserting into a two-dimensional array, then a row is inserted.<br>

The array size is not increased.  In a one-dimensional array, the cells starting with nElementNumber are moved toward the end and a value of false (.F.) is inserted at that location. With a two dimensional array, the rows are pushed down and columns are pushed to the right starting at the nElementNumber row or column.  That row or column is then filled with the value false (.F.).<br>

### See Also
[[ACOPY()]] Function<br>
[[ADEL()]] Function<br>
[[ADIR()]] Function<br>
[[AELEMENT()]] Function<br>
[[ALEN()]] Function<br>
[[ASUBSCRIPT()]] Function<br>
[[DIMENSION]] Command<br>
