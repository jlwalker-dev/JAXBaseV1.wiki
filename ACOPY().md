ACOPY(SourceArray, TargetArray [,nFirstSourceElement [,nCount [,nFirstTargetElement]]])<br>


### Remarks
Copies elements from one array to another.

### Parameters
**SourceArray**<br>
The array to copy from.<br>

**TargetArray**<br>
The array to copy to.<br>

**nFirstSourceElement**<br>
Which element to start with in the source array. <br>

**nCount**<br>
Number of elements to copy.<br>

**nFirstTargetElement**<br>
The starting element in the target array where the copy will be placed.<br>

### Example
>`* Test the ACOPY() function`<br>
>`nPCount=APRINTERS(aPrnt)`<br>
>`DIMENSION aNewList[20]`<br>
>
>`IF PCount>0`<br>
>`	IF pCount>20`<br>
>`		=ACOPY(aPrnt,aNewList,1,20)`<br>
>`	ELSE`<br>
>`		=ACOPY(aPrnt,aNewList)`<br>
>`	ENDIF`<br>
>`ENDIF`<br>
>
>`DISPLAY MEMO LIKE aNewList`<br>

### Return Value
Numeric<br><br>

### Note
When copying from an array to an existing array, the target array's size is not altered, and you need to make sure that there is enough room for the copy.  
The function copies from one array to the other as if they are one-dimensional, meaning it looks at the number of elements in the array and not the number of rows and columns.<br>

If the array does not exist, it will be created.  If the destination is not an array or large enough to accept the number of elements, an error will be generated.<br><br>

### See Also
[[ADEL()]] Function<br>
[[AELEMENT()]] Function<br>
[[AINS()]] Function<br>
[[ASCAN()]] Function<br>
[[ASORT()]] Function<br>
Functions [[A through E]]<br>
Functions [[F through L]]<br>
Functions [[M through Y]]<br>
[[How JAXBase Deals with Arrays]]<br>
