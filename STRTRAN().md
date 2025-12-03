STRTRAN(cExpression, cSearchFor, cReplaceWith)<br>


### Remarks
Replace one or more occurrences of a string found inside cExpression.<br><br>

### Parameters
**cExpression**<br>
The character string expression to search.<br>

**cSearchFor**<br>
The character expression to search for.<br>

**cReplaceWith**<br>
The character expression to replace matches of cSearchFor.<br>

**nStartOccurence**<br>
Numeric expression indicating which occurrence to start with.<br>

**nNumberToReplace**<br>
Numeric expression indicating how many occurrences to replace.<br>

**nFlags**<br>

nFlags | Description
-- | --
0 or omitted | Search is case-sensitive, and replacement is performed   with exact cReplacement text (default).
1 | Search is case-insensitive, and replacement is   performed with exact cReplacement text.
2 | Search is case-sensitive, and replacement is performed   with cReplacement altered to match the case of the found.
3 | Search is case-insensitive, and replacement is   performed with cReplacement altered to match the case of the found.

### Example

	* Demonstrate STRTRAN()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	CLEAR
	
	lcStr="The quick brown fox jumped over the lazy dog"
	? STRTRAN(lcStr,"T","t",-1,-1,1)
	? STRTRAN(lcStr,"dog","cat")
	? STRTRAN(lcStr," ","_",3,2,0)
 
### Return Value
Character<br><br>

### Note
Omitting everything after cReplaceWith or using -1 for nStartOccurence and nNumberToReplace will cause all occurrences to be replaced.<br><br>

### See Also
[[ATOKENS()]] Function<br>
[[CHRTRAN()]] Function<br>
[[STUFF()]] Function<br>
