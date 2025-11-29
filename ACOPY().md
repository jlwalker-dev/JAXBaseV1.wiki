ACOPY(SourceArray, TargetArray [,nFirstSourceElement [,nCount [,nFirstTargetElement]]])


Status
Slated for Version 0.6

Remarks
Copies elements from one array to another.

Parameters
SourceArray
The array to copy from.

TargetArray
The array to copy to.

nFirstSourceElement
Which element to start with in the source array. 

nCount
Number of elements to copy.

nFirstTargetElement
The starting element in the target array where the copy will be placed.

Example
* Test the ACOPY() function
nPCount=APRINTERS(aPrnt)
DIMENSION aNewList[20]

IF PCount>0
	IF pCount>20
		=ACOPY(aPrnt,aNewList,1,20)
	ELSE
		=ACOPY(aPrnt,aNewList)
	ENDIF
ENDIF

DISPLAY MEMO LIKE aNewList

Return Value
Numeric

Note
When copying from an array to an existing array, the target array's size is not altered, and you need to make sure that there is enough room for the copy.  
The function copies from one array to the other as if they are one-dimensional, meaning it looks at the number of elements in the array and not the number of rows and columns.
If the array does not exist, it will be created.  If the destination is not an array or large enough to accept the number of elements, an error will be generated.

See Also
ADEL( ) Function
AELEMENT( ) Function
AINS( ) Function
ASCAN( ) Function
ASORT( ) Function
How JAXBase Deals with Arrays
