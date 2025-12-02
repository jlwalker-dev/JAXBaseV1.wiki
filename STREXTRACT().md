STREXTRACT(cSearchExpression, cBeginDelim [, cEndDelim [, nOccurrence [, nFlag]]]])


Remarks
Extracts a string bounded by two delimiters.

Parameters
cSearchExpression
Character expression used to extract information bounded by delimiters.

cBeginDelim
Character expression holding the left delimiter.

cEndDelim
Character expression holding the right delimiter.

nOccurrence
Numeric expression indicating which occurrence to retrieve.

nFlag
Numeric expression indicating options on the retrieval.  The values are additive.



Value | Description
-- | --
1 | Case-insensitive search.
2 | End delimiter optional.    If the end delimiter is not found, the rest of the string is returned.
4 | Include the delimiters in the expression.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET EXCLUSIVE ON
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

lcStr="Title: Bourne Supremacy Length: 108m Gross: $291M"
? STREXTRACT(lcStr,"Title: "," Length:")	&& Returns "Bourne Supremacy"
? STREXTRACT(lcStr,"Length: "," Gross:")	&& Returns "108m"
? STREXTRACT(lcStr,"gross: ","",1,5)		&& Returns "$291M"

lcStr="123|144|155"
? STREXTRACT(lcStr,"|","|",2,2)			&& Returns "155"


Return Value
Character
 
Note
The default is to perform a case sensitive search, with both delimiters required (nFlag omitted or 0).

If cBeginDelim is empty, then the search starts at the beginning of the string.  If cEndDelim is empty, the search ends at the end of the string.

See Also
ATOKENS() Function
STRTRAN() Function
AT() Function
RAT() Function
SUBSTR() Function
