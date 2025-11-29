ADEL(ArrayName, nElementNumber [,1|2])

Remarks
Deletes an element from a one-dimensional array or a row or column from a two-dimensional array but does not change the size of the array.

Parameters
ArrayName
Specifies the array to alter.

nElementNumber
Specifies which element, row, or column to remove.

1|2
With a two-dimensional array, the value of 1 will delete the row while 2 will delete the specified column.

Example
* Demonstrate ADEL()
DIMENSION aMyArray[5,5]
FOR i=1 to 5
	FOR j=1 to 5
		aMyArray(i,j)=(i-1)*5+j
	ENDFOR
ENDFOR

* Displays 25 element values ranging from 1 to 25
DISPLAY MEMORY LIKE aMyArray  

ADEL(aMyArray,1,1)
ADEL(aMyArray,5,2)

* Displays 25 element values but row 5 is filled with 
* a false value (.F.) as is column 5
* Values 1-5 plus 10, 15, 20, and 25 are now missing
DISPLAY MEMORY LIKE aMyArray  


Return Value
Numeric
