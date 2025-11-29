ATLINE(cSearchExpression, cExpressionToSearch, [,nOccurence] [, cParseCharacter))


Status
Version 0.6

Remarks
Search an expression for a matching expression returning which line it was found.

Parameters
cSearchExpression
The character expression to be used in the search.

cExpresionToSearch
The character expression to be used in the search.  The expression may be a character field or memo field.

nOccurrence
Which occurrence to return.  If omitted, 1 is assumed.  A value less than 1 always returns 0.

cParseCharacter
The character to use to terminate a line, such as CHR(13).  If omitted, then the SET MEMOWIDTH value is used.  If using SET MEMOWIDTH and its value is set to 0 then 1 is always returned for a match.

Example
* Demonstrate ATLINE()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE

lcString="Fourscore and seven years ago our fathers brought forth,"+CHR(13);
 	+"on this continent, a new nation, conceived in liberty, and"+CHR	(13);
+"dedicated to the proposition that all men are created equal."+CHR(13);
+"Now we are engaged in a great civil war, testing whether that"+CHR(13);
+"nation, or any nation so conceived, and so dedicated, can "+CHR(13);
+"long endure."

? ATLINE("and",lcString,1,chr(13))	&& Returns 1
? ATLINE("and",lcString,2,chr(13))	&& Returns 2
? ATLINE("now",lcString,1,chr(13))	&& Returns 0



Return Value
Numeric

 
Note
ATLINE() is a case sensitive search.

If the search is successful, the line where the match was found is returned, otherwise 0 is returned.

If using SET MEMOWIDTH and its value is set to 0 then 1 is always returned for a match.


See Also
$ Operator
AT( ) Function
ATC( ) Function
ATCLINE( ) Function
INLIST( ) Function
LEFT( ) Function
MLINE( ) Function
OCCURS( ) Function
RAT( ) Function
RATLINE( ) Function
RIGHT( ) Function
SUBSTR( ) Function
SET MEMOWIDTH Command
