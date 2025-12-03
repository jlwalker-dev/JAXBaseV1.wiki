RATLINE(cSearchExpression, cExpressionToSearch, [,nOccurence] [, cParseCharacter))<br>


### Remarks
Search an expression for the last matching expression, returning which line it was found.<br><br>

### Parameters
**cSearchExpression**<br>
The character expression to be used in the search.<br>

**cExpresionToSearch**<br>
The character expression to be used in the search.  The expression may be a character field or memo field.<br>

**nOccurrence**<br>
Which occurrence to return.  If omitted, 1 is assumed.  A value less than 1 always returns 0.<br>

**cParseCharacter**<br>
The character to use to terminate a line, such as CHR(13).  If omitted, then the SET MEMOWIDTH value is used.  If using SET MEMOWIDTH and its value is set to 0 then 1 is always returned for a match.<br><br>

### Example

	* Demonstrate RATLINE()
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
	
	? RATLINE("and",lcString,1,chr(13))	&& Returns 2
	? RATLINE("and",lcString,2,chr(13))	&& Returns 1
	? RATLINE("now",lcString,1,chr(13))	&& Returns 0


### Return Value
Numeric<br><br>

 
### Note
RATLINE() is a case sensitive search.<br>

If the search is successful, the line where the match was found is returned, otherwise 0 is returned.<br>

If using SET MEMOWIDTH and its value is set to 0 then 1 is always returned for a match.<br><br>


### See Also
[[$]] Operator<br>
[[AT()]] Function<br>
[[ATC()]] Function<br>
[[ATCLINE()]] Function<br>
[[ATLINE()]] Function<br>
[[INLIST()]] Function<br>
[[LEFT()]] Function<br>
[[MLINE()]] Function<br>
[[OCCURS()]] Function<br>
[[RAT()]] Function<br>
[[RIGHT()]] Function<br>
[[SET MEMOWIDTH]] Command<br>
[[SUBSTR()]] Function<br>
