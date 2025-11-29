ASCAN(ArrayName,eExpression [,nStartElement [,nElementsSearched [,nSearchColumn [,nFlags ]]]])


Remarks
Searches an array for an element matching the expression.

Parameters
Array Name
Name of the array to search.

eExpression
The expression to search for in the array.

nStartElement
Starting element for the search.  If omitted, the entire array is searched. Specifying a 0 or negative number is the same as omitting the value.

nElementsSearched
Specifies how many elements to search.  If you don't include nStartElement and nElementSearched, the search begins with the first array element and continues to the last array element if you do not specify nSearchColumn.  Specifying 0 or a negative number is the same as omitting the value.

nSearchColumn
Specifies if only a column should be searched.  Using 0 or a negative number will cause the whole array to be searched.

nFlags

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

Example
* Demonstrate ASCAN()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties")
COPY ALL TO ARRAY laCounties FOR STATE="CT"

* The following all return the 
* array element for Hartfield, CT
? ASCAN(laCounties,"Hart")
? ASCAN(laCounties,"HART",0,0,1)
? ASCAN(laCounties,"Hartfield",0,0,2)
? ASCAN(laCounties,"HARTFIELD",0,0,3)


Return Value
Numeric

Note
If a match is found, ASCAN() returns the number of the element or row containing the expression.  If a match cannot be found, ASCAN() returns 0.

Unless you specify a search column, nFlag 4 – 7 does not as useful as flags 0 - 3.

When searching, if using EXACT ON with nFlag, the match must be exact with all characters matching.  With EXACT OFF, then as long as the element matches to the end of the expression, you have a match.

You must provide all parameters in or order to use the nFlag parameter, but nStartElement and nElementsSearched can be 0 or a negative number, which is the same as you omitted them.

See Also
ADEL( ) Function
ADIR( ) Function
AELEMENT( ) Function
AFIELDS( ) Function
AINS( ) Function
ASORT( ) Function
ASUBSCRIPT( ) Function
DIMENSION Command
SET EXACT Command
