ATLINE(cSearchExpression, cExpressionToSearch, [,nOccurence] [, cParseCharacter))<br>

### Remarks
Search an expression for a matching expression returning which line it was found.<br>

### Parameters
**cSearchExpression**<br>
The character expression to be used in the search.<br>

**cExpresionToSearch**<br>
The character expression to be used in the search.  The expression may be a character field or memo field.<br>

**nOccurrence**<br>
Which occurrence to return.  If omitted, 1 is assumed.  A value less than 1 always returns 0.<br>

**cParseCharacter**<br>
The character to use to terminate a line, such as CHR(13).  If omitted, then the SET MEMOWIDTH value is used.  If using SET MEMOWIDTH and its value is set to 0 then 1 is always returned for a match.<br>

### Example
>`* Demonstrate ATLINE()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>
>`lcString="Fourscore and seven years ago our fathers brought forth,"+CHR(13);`<br>
>` 	+"on this continent, a new nation, conceived in liberty, and"+CHR(13);`<br>
>`+"dedicated to the proposition that all men are created equal."+CHR(13);`<br>
>`+"Now we are engaged in a great civil war, testing whether that"+CHR(13);`<br>
>`+"nation, or any nation so conceived, and so dedicated, can "+CHR(13);`<br>
>`+"long endure."`<br>
>
>`? ATLINE("and",lcString,1,chr(13))	&& Returns 1`<br>
>`? ATLINE("and",lcString,2,chr(13))	&& Returns 2`<br>
>`? ATLINE("now",lcString,1,chr(13))	&& Returns 0`<br>


### Return Value
Numeric<br>

 
### Note
ATLINE() is a case-sensitive search.<br>

If the search is successful, the line where the match was found is returned, otherwise 0 is returned.<br>

If using SET MEMOWIDTH and its value is set to 0 then 1 is always returned for a match.<br>


### See Also
[[$ Operator]]<br>
[[AT()]] Function<br>
[[ATC()]] Function<br>
[[ATCLINE()]] Function<br>
[[INLIST()]] Function<br>
[[LEFT()]] Function<br>
[[MLINE()]] Function<br>
[[OCCURS()]] Function<br>
[[RAT()]] Function<br>
[[RATLINE()]] Function<br>
[[RIGHT()]] Function<br>
[[SUBSTR()]] Function<br>
[[SET MEMOWIDTH]] Command<br>
