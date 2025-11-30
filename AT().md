AT(cSearchExpression, cExpressionSearched [, nOccurrence])<br>


### Remarks
Search a character expression or memo field for the occurrence of another character expression.<br><br>

### Parameters
**cSearchExpression**<br>
The character expression to be used in the search.<br>

**cExpresionToSearch**<br>
The character expression to be used in the search.  The expression may be a character field or memo field.<br>

**nOccurrence**<br>
Which occurrence to return.  If omitted, 1 is assumed.  A value less than 1 always returns 0.<br>


### Example
>`* Demonstrate ASCAN()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>
>`aStr="FOUR SCORE"`<br>
>`? AT("O",aStr)	&& Returns 2`<br>
>`? AT("O",aStr,2)	&& Returns 8`<br>
>`? AT("s",aStr)	&& Returns 0`<br>



### Return Value
Numeric<br><br>

### Note
AT() is case sensitive.  Use ATC to perform a case-insensitive search.<br>

If the indicated cSearchExpression or occurrence of same is not found, then 0 is returned.<br>

The value returned indicates the starting position of the first character of the matched cSearchExpression.<br>



 
### See Also
[[AT_C()]] Function<br>
[[ATCC()]] Function<br>
[[ATLINE()]] Function<br>
[[LEFT()]] Function<br>
[[RAT()]] Function<br>
[[RATLINE()]] Function<br>
[[RIGHT()]] Function<br>
[[SUBSTR()]] Function<br>
[[SUBSTRC()]] Function<br>
[[STREXTRACT()]] Function<br>
[[$]] Operator<br>
[[OCCURS()]] Function<br>
[[INLIST()]] Function<br>
