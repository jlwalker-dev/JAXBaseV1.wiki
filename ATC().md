ATC(cSearchExpression, cExpressionToSearch, nFlags)


Status
Version 0.6

Remarks
Search a character expression or memo field for the occurrence of another character expression and returns how many occurrences were found.

Parameters
cSearchExpression
The character expression to be used in the search.

cExpresionToSearch
The character expression to be used in the search.  The expression may be a character field or memo field.

nFlags
If omitted, the default is 0, which means a case sensitive partial-word match


Value   (Additive) | Description
-- | --
1 | Case insensitive search
2 | Whole word only

Example
* Demonstrate ASCAN()
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE

aStr="FOUR SCORE"
? AT("O",aStr)	&& Returns 2
? AT("o",aStr,2)	&& Returns 8
? AT("s",aStr)	&& Returns 6



Return Value
Numeric

 
Note
ATC() is case insensitive.  Use AT() to perform a case sensitive search.

If the indicated cSearchExpression or occurrence of same is not found, then 0 is returned.

The value returned indicates the starting position of the first character of the matched cSearchExpression.

See Also
AT() Function
RAT() Function
