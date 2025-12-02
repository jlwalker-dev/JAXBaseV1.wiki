RAT(cSearchExpression, cExpressionSearched [, nOccurrence])<br>


### Remarks
Search a character expression or memo field for the last occurrence of another character expression.<br><br>

### Parameters
**cSearchExpression**<br>
The character expression to be used in the search.<br>

**cExpresionToSearch**<br>
The character expression to be used in the search.  The expression may be a character field or memo field.<br>

**nOccurrence**<br>
Which occurrence to return.  If omitted, 1 is assumed.  A value less than 1 always returns 0.<br><br>


### Example

	* Demonstrate ASCAN()
	CLEAR ALL
	CLOSE ALL
	SET CONSOLE ON
	ACTIVATE CONSOLE
	
	aStr="FOUR SCORE"
	? RAT("O",aStr)	&& Returns 8
	? RAT("O",aStr,2)	&& Returns 2
	? RAT("s",aStr)	&& Returns 0


### Return Value
Numeric<br><br>

### Note
RAT() is case sensitive. <br>

If the indicated cSearchExpression or occurrence of same is not found, then 0 is returned.<br>

The value returned indicates the starting position of the first character of the matched cSearchExpression.<br><br>

### See Also
$ Operator<br>
[[AT()]] Function<br>
AT_C() Function<br>
[[ATCC()]] Function<br>
[[ATLINE()]] Function<br>
[[LEFT()]] Function<br>
[[RATLINE()]] Function<br>
[[RIGHT()]] Function<br>
[[SUBSTR()]] Function<br>
SUBSTRC() Function<br>
[[STREXTRACT()]] Function<br>
[[OCCURS()]] Function<br>
[[INLIST()]] Function<br>
