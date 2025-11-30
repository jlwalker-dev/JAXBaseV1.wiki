ATC(cSearchExpression, cExpressionToSearch, nFlags)<br>


### Remarks
Search a character expression or memo field for the occurrence of another character expression and returns how many occurrences were found.<br><br>

### Parameters
**cSearchExpression**<br>
The character expression to be used in the search.<br>

**cExpresionToSearch**<br>
The character expression to be used in the search.  The expression may be a character field or memo field.<br>

**nFlags**<br>
If omitted, the default is 0, which means a case-sensitive partial-word match<br>

Value   (Additive) | Description
-- | --
1 | Case insensitive search
2 | Whole word only


### Example
>`* Demonstrate ASCAN()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>
>`aStr="FOUR SCORE"`<br>
>`? AT("O",aStr)	&& Returns 2`<br>
>`? AT("o",aStr,2)	&& Returns 8`<br>
>`? AT("s",aStr)	&& Returns 6`<br>

### Return Value
Numeric<br><br>

 
### Note
ATC() is case-insensitive.  Use AT() to perform a case-sensitive search.<br>

If the indicated cSearchExpression or occurrence of same is not found, then 0 is returned.<br>

The value returned indicates the starting position of the first character of the matched cSearchExpression.<br><br>

### See Also
[[AT()]] Function<br>
[[RAT()]] Function<br>
