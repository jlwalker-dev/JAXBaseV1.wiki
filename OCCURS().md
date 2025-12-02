OCCURS(cSearchExpression, cExpressioToSearch)


Status
Slated for Version 0.6

Remarks
Returns the number of times a string occurs in another string.

Parameters
cSearchExpression
Character expression of string to search for in cExpressionToSearch.

cExpressionToSearch
Character expression to use in searching for cSearchExpression.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

lcString="Fourscore and seven years ago our fathers brought forth,"+CHR(13);
 	+"on this continent, a new nation, conceived in liberty, and"+CHR	(13);
+"dedicated to the proposition that all men are created equal."+CHR(13);
+"Now we are engaged in a great civil war, testing whether that"+CHR(13);
+"nation, or any nation so conceived, and so dedicated, can "+CHR(13);
+"long endure."

? OCCURS("f",lcString)		&& Returns 2
? OCCURS("F",UPPER(lcString))	&& Returns 2


Return Value
Numeric

Note
OCCURS() is case sensitive.

OCCURS() returns 0 if cSearchExpression isn't found in cExpressionToSearch.

See Also
$ Operator
AT() Function
ATLINE() Function
RAT() Function
RATLINE() Function
INLIST() Function
