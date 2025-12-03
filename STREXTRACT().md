STREXTRACT(cSearchExpression, cBeginDelim [, cEndDelim [, nOccurrence [, nFlag]]]])<br>


### Remarks
Extracts a string bounded by two delimiters.<br><br>

### Parameters
**cSearchExpression**<br>
Character expression used to extract information bounded by delimiters.<br>

**cBeginDelim**<br>
Character expression holding the left delimiter.<br>

**cEndDelim**<br>
Character expression holding the right delimiter.<br>

**nOccurrence**<br>
Numeric expression indicating which occurrence to retrieve.<br>

**nFlag**<br>
Numeric expression indicating options on the retrieval.  The values are additive.<br>

Value | Description
-- | --
1 | Case-insensitive search.
2 | End delimiter optional.    If the end delimiter is not found, the rest of the string is returned.
4 | Include the delimiters in the expression.

<br>

### Example

	* Demonstrate STREXTRACT()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	lcStr="Title: Bourne Supremacy Length: 108m Gross: $291M"
	? STREXTRACT(lcStr,"Title: "," Length:")	&& Returns "Bourne Supremacy"
	? STREXTRACT(lcStr,"Length: "," Gross:")	&& Returns "108m"
	? STREXTRACT(lcStr,"gross: ","",1,5)		&& Returns "$291M"
	
	lcStr="123|144|155"
	? STREXTRACT(lcStr,"|","|",2,2)			&& Returns "155"


### Return Value
Character<br><br>
 
### Note
The default is to perform a case sensitive search, with both delimiters required (nFlag omitted or 0).<br>

If cBeginDelim is empty, then the search starts at the beginning of the string.  If cEndDelim is empty, the search ends at the end of the string.<br><br>

### See Also
[[ATOKENS()]] Function<br>
[[STRTRAN()]] Function<br>
[[AT()]] Function<br>
[[RAT()]] Function<br>
[[SUBSTR()]] Function<br>
