AT(cSearchExpression, cExpressionSearched [, nOccurrence])


Remarks
Search a character expression or memo field for the occurrence of another character expression.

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
? AT("O",aStr)	&& Returns 2
? AT("O",aStr,2)	&& Returns 8
? AT("s",aStr)	&& Returns 0



Return Value
Numeric

Note
AT() is case sensitive.  Use ATC to perform a case insensitive search.

If the indicated cSearchExpression or occurrence of same is not found then 0 is returned.

The value returned indicates the starting position of the first character of the matched cSearchExpression.



 
See Also
AT_C( ) Function
ATCC( ) Function
ATLINE( ) Function
LEFT( ) Function
RAT( ) Function
RATLINE( ) Function
RIGHT( ) Function
SUBSTR( ) Function
SUBSTRC( ) Function
STREXTRACT( ) Function
$ Operator
OCCURS( ) Function
INLIST( ) Function
