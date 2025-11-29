ALLTRIM(cExpression, [, nFlags][, cParseChar1 [, cParseChar2 [, ...]]])


Remarks
Removes leading and trailing characters matching default or provided parameters.

Parameters
cExpression
Character or Binary Character expression that is to be trimmed.

nFlags – May be omitted
0 – (default) Case sensitive comparison of parse characters.
1 – Case insensitive comparison of parse characters.
2 – Remove only the first leading and trailing of each parse expression (case sensitive)
3 – Remove only the first leading and trailing of each parse expression (case insensitive)

cParseChars1 [, cParseChars2 [, ...]]
Optional parameters specifying one or more-character strings to remove from the beginning and end of cExpression.

Example
SET CONSOLE ON
ACTIVATE CONSOLE
SET MEMO WIDTH TO 0	&& Turns off memo width tracking
CLEAR ALL
CLEAR

aStr=”aAbBcCHELLO THERE!aABbCc”

? ALLTRIM(aStr,”A”,”a”,”B”,”b”,”c”)
? ALLTRIM(aStr,”A”,”a”,”B”,”b”,”c”,1)
? ALLTRIM(aStr,”A”,”a”,”B”,”b”,”c”,2)
? ALLTRIM(aStr,”A”,”a”,”B”,”b”,”c”,3)

Returns
Character

Note
If no parse characters are provided, then both CHR(0) and CHR(32) are assumed.

See Also
ALINES() Function
ATLINE( ) Function
MEMLINES( ) Function
SET MEMOWIDTH Command
JAXBase Character Functions
