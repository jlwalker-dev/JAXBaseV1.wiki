RAT(cSearchExpression, cExpressionSearched [, nOccurrence])


Remarks
Search a character expression or memo field for the last occurrence of another character expression.

Parameters
cSearchExpression
The character expression to be used in the search.

cExpresionToSearch
The character expression to be used in the search.  The expression may be a character field or memo field.

nOccurrence
Which occurrence to return.  If omitted, 1 is assumed.  A value less than 1 always returns 0.


Example
* Demonstrate ASCAN()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE

aStr="FOUR SCORE"
? RAT("O",aStr)	&& Returns 8
? RAT("O",aStr,2)	&& Returns 2
? RAT("s",aStr)	&& Returns 0


Return Value
Numeric

Note
RAT() is case sensitive. 

If the indicated cSearchExpression or occurrence of same is not found, then 0 is returned.

The value returned indicates the starting position of the first character of the matched cSearchExpression.



 
See Also
$ Operator
AT( ) Function
AT_C( ) Function
ATCC( ) Function
ATLINE( ) Function
LEFT( ) Function
RATLINE( ) Function
RIGHT( ) Function
SUBSTR( ) Function
SUBSTRC( ) Function
STREXTRACT( ) Function
OCCURS( ) Function
INLIST( ) Function
