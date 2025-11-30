ADEL(ArrayName, nElementNumber [,1|2])<br>

### Remarks
Deletes an element from a one-dimensional array or a row or column from a two-dimensional array but does not change the size of the array.<br><br>

### Parameters
**ArrayName**<br>
Specifies the array to alter.<br>

**nElementNumber**<br>
Specifies which element, row, or column to remove.<br>

**1|2**<br>
With a two-dimensional array, the value of 1 will delete the row while 2 will delete the specified column.<br><br>

### Example
>`* Demonstrate ADEL()`<br>
>`DIMENSION aMyArray[5,5]`<br>
>`FOR i=1 to 5`<br>
>`	FOR j=1 to 5`<br>
>`		aMyArray(i,j)=(i-1)*5+j`<br>
>`	ENDFOR`<br>
>`ENDFOR`<br>
>
>`* Displays 25 element values ranging from 1 to 25`<br>
>`DISPLAY MEMORY LIKE aMyArray  `<br>
>
>`ADEL(aMyArray,1,1)`<br>
>`ADEL(aMyArray,5,2)`<br>
>
>`* Displays 25 element values but row 5 is filled with `<br>
>`* a false value (.F.) as is column 5`<br>
>`* Values 1-5 plus 10, 15, 20, and 25 are now missing`<br>
>`DISPLAY MEMORY LIKE aMyArray  `<br>


### Return Value
Numeric<br>
