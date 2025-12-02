STRTRAN(cExpression, cSearchFor, cReplaceWith)


Remarks
Replace one or more occurrences of a string found inside cExpression.

Parameters
cExpression
The character string expression to search.

cSearchFor
The character expression to search for.

cReplaceWith
The character expression to replace matches of cSearchFor.

nStartOccurence
Numeric expression indicating which occurrence to start with.

nNumberToReplace
Numeric expression indicating how many occurrences to replace.

nFlags

nFlags | Description
-- | --
0 or omitted | Search is case-sensitive, and replacement is performed   with exact cReplacement text (default).
1 | Search is case-insensitive, and replacement is   performed with exact cReplacement text.
2 | Search is case-sensitive, and replacement is performed   with cReplacement altered to match the case of the found.
3 | Search is case-insensitive, and replacement is   performed with cReplacement altered to match the case of the found.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

lcStr="The quick brown fox jumped over the lazy dog"
? STRTRAN(lcStr,"T","t",-1,-1,1)
? STRTRAN(lcStr,"dog","cat")
? STRTRAN(lcStr," ","_",3,2,0)
 
Return Value
Character

Note
Omitting everything after cReplaceWith or using -1 for nStartOccurence and nNumberToReplace will cause all occurrences to be replaced.

See Also
ATOKENS() Function
CHRTRAN() Function
STUFF() Function
