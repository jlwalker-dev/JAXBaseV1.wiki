ASCAN(ArrayName,eExpression [,nStartElement [,nElementsSearched [,nSearchColumn [,nFlags ]]]])<br>


### Remarks
Searches an array for an element matching the expression.<br><br>

### Parameters
**Array Name**<br>
Name of the array to search.<br>

**eExpression**<br>
The expression to search for in the array.<br>

**nStartElement**<br>
Starting element for the search.  If omitted, the entire array is searched. Specifying a 0 or negative number is the same as omitting the value.<br>

**nElementsSearched**
Specifies how many elements to search.  If you don't include nStartElement and nElementSearched, the search begins with the first array element and continues to the last array element if you do not specify nSearchColumn.  Specifying 0 or a negative number is the same as omitting the value.<br>

**nSearchColumn**<br>
Specifies if only a column should be searched.  Using 0 or a negative number will cause the whole array to be searched.<br>

**nFlags**<br>

nFlag | Bit | Description
-- | -- | --
0 | 0000 | Case Senstive; Exact OFF; Return element number
1 | 0001 | Case Insensitive; Exact OFF; Return element number
2 | 0010 | Case Sensitvie; Exact ON; Return element number
3 | 0011 | Case Insensitive; Exact ON; Return element number
4 | 0100 | Case Senstive; Exact OFF; Return row number
5 | 0101 | Case Insensitive; Exact OFF; Return row number
6 | 0110 | Case Sensitvie; Exact ON; Return row number
7 | 0111 | Case Insensitive; Exact ON; Return row number

<br>

### Example
>`* Demonstrate ASCAN()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`USE (_JAXFolder+"data\counties")`<br>
>`COPY ALL TO ARRAY laCounties FOR STATE="CT"`<br>
>
>`* The following all return the `<br>
>`* array element for Hartfield, CT`<br>
>`? ASCAN(laCounties,"Hart")`<br>
>`? ASCAN(laCounties,"HART",0,0,1)`<br>
>`? ASCAN(laCounties,"Hartfield",0,0,2)`<br>
>`? ASCAN(laCounties,"HARTFIELD",0,0,3)`<br>


****Return Value
Numeric<br><br>

****Note
If a match is found, ASCAN() returns the number of the element or row containing the expression.  If a match cannot be found, ASCAN() returns 0.<br>

Unless you specify a search column, nFlag 4 – 7 does not as useful as flags 0 - 3.<br>

When searching, if using EXACT ON with nFlag, the match must be exact with all characters matching.  With EXACT OFF, then as long as the element matches to the end of the expression, you have a match.<br>

You must provide all parameters in or order to use the nFlag parameter, but nStartElement and nElementsSearched can be 0 or a negative number, which is the same as you omitted them.<br><br>

### See Also
[[ADEL()]] Function<br>
[[ADIR()]] Function<br>
[[AELEMENT()]] Function<br>
[[AFIELDS()]] Function<br>
[[AINS()]] Function<br>
[[ASORT()]] Function<br>
[[ASUBSCRIPT()]] Function<br>
[[DIMENSION]] Command<br>
[[SET EXACT]] Command<br>
